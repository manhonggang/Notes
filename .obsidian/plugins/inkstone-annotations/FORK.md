# 本地分支说明：跨行标注 + 下划线颜色 + 书签 + 列表段落标注（1.2.5）

本目录是上游 [bufan1024/obsidian-inkstone-annotations](https://github.com/bufan1024/obsidian-inkstone-annotations)
1.2.0 的本地修改版，做了三件事：**支持跨行标注**、**给下划线加四色**、**新增书签**。

上游行为：选区里出现换行就直接拒绝（`src/core.cjs` 的 `validateSelection` 抛出
「请只选择同一行中的文字，分段添加标注。」）；下划线固定用正文颜色，不能选色。

## 改动内容

- 多行选区按行拆分，每行一个 `<u>` / `<mark>` 包裹，行首的 `>`、`-`、`1.`、`#`、`- [ ]` 等结构符号
  留在标记外；段落之间的空行原样保留。
- 这些包裹共用 `data-inkstone-group="inkstone-gN"`，脚注引用只挂在最后一行，因此只产生一条逻辑标注：
  侧栏一张卡片、导出一条摘录、删除/改样式一次处理全部行。
- 单行标注的源码格式完全不变（不写 `data-inkstone-group`），旧笔记无需迁移。
- HTML 保护范围改为按段落（空行分隔）计算：旧实现从文件开头累计未闭合标签，网页剪藏里一个没闭合的 `<table>`/`<iframe>`/`<sup>` 会让后面所有选区都报「选区位于暂不支持的 HTML 元素内」；现在 insideUnsupportedHtml 与 htmlSyntaxProtection 都用 paragraphRange 限定段落范围，段落内仍未闭合的元素仍然会阻止标注。
- 结构前缀不再必须手动避开：选中整行 `- 项` / `1. 项` / `- [ ] 项` / `> 项` / `## 标题` 时，
  单行路径会自动把前缀与行尾空白排除在包裹外（`selectionSegments` 的单行分支）。
- 阅读视图支持列表项、标题、以及跨多行源码的引用段落和列表续行：`readingSection` 先按源码行切分渲染块，
  逐行去掉 `>`、`-`、`1.`、`#` 前缀、缩进和行尾空白，再按 `\n`（软换行）或无分隔符（`<br>` 硬换行）合成整块文本，
  得到整块渲染文字到源码偏移的逐字映射；同一列表里重复文字的条目按兄弟顺序对齐，跨行选区交给
  `selectionSegments` 逐行处理，前缀与空行仍留在标记外。
- `captureReading` 支持跨块选区（多个 `li`、多个段落）：起始块和结束块分别做映射，取起点与终点的源码偏移，
  再交给 `selectionSegments` 按行拆分，因此一次框选多条项目符号会生成一条带分组号的跨行标注。
- `projectInlineText` 进一步覆盖行内代码（映射到反引号内文字，交由保护规则拒绝写入）、行内链接
  （`[文字](url)` 映射到显示文字）、内部链接（`[[笔记|别名]]`、`[[笔记#小节]]` 映射到显示文本）和
  callout 标题（`> [!note] 标题` 去掉标记后映射），因此大量「此选区含有复杂格式」提示消失；嵌入
  `![[…]]`、原始 HTML、表格单元格仍会回退到编辑视图。
- 新增设置 `readingLoose`（阅读视图宽容模式，默认关闭）：精确映射失败时改为标注所在整段，并提示
  「无法精确定位选区，已按整段标注。」。
- 新增命令 `repair-annotations`（墨读：修复嵌套标注）：`repairNestedAnnotations` 会把
  `<mark 组><mark>文字</mark></mark>` 这类历史遗留的嵌套外层拆掉，保留内层标注；已经用它修好
  用户库里的 1 处（`见闻资料/Rules of Play/Rules-of-Play-中文校对本.md` 第 2634 行，修复前已备份
  `.bak-inkstone-20261213`）。
- 阅读视图段落过期处理：`sectionFresh` 允许「段落之前的内容未变」时继续映射；否则触发
  `previewMode.rerender(true)` 并提示「笔记刚刚更新，正在重新渲染」，不再直接报「笔记正在更新」。
- `processReadingSection` 在 DOM 节点数与记录数不一致时按文字顺序配对，异常标记不再让整段标注
  失去点击（删除/编辑）能力；诊断日志新增 `filePath` 字段。
- 解析器接受这个分组属性；`annotationAt` 只放行 `data-inkstone-group`，其它未知属性仍然拒绝。
- 表格行、代码块、公式、frontmatter、行内代码、已有标注内部等区域仍然受保护；跨行报错会带行号，
  例如「第 3 行：选区包含行内代码……」。
- `selectionSegments()` 是新的按行校验入口，`groupAnnotations()` 把分段记录折叠成逻辑标注。

### 下划线颜色

- 下划线和高亮共用 `inkstone-yellow` / `inkstone-green` / `inkstone-blue` / `inkstone-rose` 四个颜色类名：
  `<u class="inkstone-underline inkstone-green">文字</u>`。
- 没有颜色类名的 `<u class="inkstone-underline">` 继续用正文色，旧笔记不改格式；菜单和快捷条里对应
  「下划线（默认）」。
- 形状：`annotationMarkup()` 统一拼颜色类名；`annotationAt()` 现在也接受 `u` 上的颜色类名（仍只放行这一组）；
  `validateStyle()` 允许下划线的 `color` 为 `null`。
- 交互：快捷条和标注小菜单变成「四色高亮 + 四色下划线 + 默认下划线」，高亮与下划线分别记住上次用的颜色
  （`settings.lastColor` / `settings.lastUnderlineColor`）。
- 显示：彩色时线条用对应颜色（`text-decoration-color`）；墨水屏（灰阶）模式下改为线型区分——黄色实线、
  绿色双线、蓝色点线、粉色虚线。侧栏卡片、样式按钮与标注弹窗的色块同步显示对应线条。
- 侧栏筛选：颜色筛选同时匹配该颜色的高亮与下划线；「下划线」筛选包含所有颜色的下划线。

### 书签

- 书签是正文里的一个空 span，不显示文字，随文件同步、不需要索引：
  `<span class="inkstone-bookmark" data-inkstone-bookmark="inkstone-b1"></span>`。
- 入口：选中文字后点快捷条上新加的「书签」按钮（就在「划线」旁），或在编辑视图/阅读视图右键菜单选「墨读：添加书签」；
  命令面板的 `add-bookmark` 仍保留，没有选区时按光标位置添加。
- 插入位置固定为「当前行正文开头」：`#`、`-`、`1.`、`>`、`- [ ]` 等结构符号留在标记前；光标在空行时挂到下一段，
  文档末尾的空行则回退到上一段。代码块、frontmatter、公式、表格行、分隔线、外来 HTML 块会拒绝插入。
- 同一段落只保留一个书签：该行已有标记时再次添加会提示「该段落已有书签。」。
- 插入后会做一次自检：`parseAnnotations` 数量不变且新书签能被解析，否则判定该位置不安全并拒绝写入。
- 编辑视图用 CodeMirror widget 把标记替换成 🔖 图标（光标进入时露出源码），点击打开「跳转 / 删除」菜单。
- 阅读视图在渲染层给 span 打 `data-inkstone-bookmark-from`、`role="button"`、`tabindex`，点击／聚焦回车／右键都能打开
  「跳转到书签 / 删除书签」菜单；侧栏跳转优先按 `data-inkstone-bookmark-from`，其次按书签 id 查找，都没有才切到源码视图定位。
- 侧栏顶部新增书签区块：章节标题（无标题则用该行摘要）+ 行号，点击跳转、可删除、带「添加」按钮；
  区块只在该笔记有书签时出现，避免影响原有布局。
- 新命令：`add-bookmark`（墨读：添加书签，编辑视图取光标、阅读视图取当前段落）、`jump-bookmark`（FuzzySuggestModal 选书签跳转）。
- 书签标记对选区透明：书签固定插在行首，从行首开始选字会把 `<span class="inkstone-bookmark">…</span>`
  带进选区。`selectionSegments` 现在会跳过段首的书签节点（`skipBookmarkSpans`），
  `projectReadingParagraph` 也把书签当作不可见字符跳过；落在选区中部的书签会明确提示「选区包含书签标记」。
- 失败不再静默：快捷条捕获选区失败时会弹出原因提示（5 秒内同因去重），并把事件写入
  `.obsidian/plugins/inkstone-annotations/diagnostics.log`；插件加载成功/失败也会记一行，便于排查。

### 行内 Markdown 强调

- 成对的行内强调标记不再被拒绝：`**加粗**`、`__加粗__`、`*斜体*`、`_斜体_`、`~~删除~~`、`==高亮==`
  可以包含在选区里，包裹后的 `<u>**粗体**</u>` 仍会正常渲染；只截断多字符标记（如只选中半个 `**`）时报错
  「选区截断了 Markdown 强调标记」。`validateSelection` 用 `splitEmphasisToken` 做奇偶校验，
  单个 `*`、`_`（如 `2 * 3`、`some_name`）保持原样。
- 阅读视图新增 `projectInlineText`：把成对强调标记当成不可见字符做逐字映射，`readingSection` 在精确投影
  匹配失败后回退到它；`snapEmphasisRange` 会把跨过标记端点的选区外扩到完整标记对，避免写出被截断的 `**`。
- 编辑视图捕获选区时同样调用 `snapEmphasisRange`，两边行为一致。
- 显示用 `stripEmphasis`：实时预览 widget、侧栏卡片与导出摘录都显示去掉标记的纯文本。

源码索引（相对本目录）：

| 位置 | 作用 |
| --- | --- |
| `src/core.cjs` `selectionSegments` | 跨行选区拆行、去结构前缀、逐行校验 |
| `src/core.cjs` `annotationMarkup` | 生成带颜色类名和（跨行时）`data-inkstone-group` 的包裹 |
| `src/core.cjs` `groupAnnotations` | 把同组包裹折叠成一条标注 |
| `src/core.cjs` `buildAnnotationPlan` / `buildEditAnnotationPlan` / `buildRemoveAnnotationPlan` | 跨行创建、改样式/想法、删除 |
| `src/plugin.cjs` `groupsFor` / `recordAt` | 侧栏、菜单、命令统一按逻辑标注处理 |
| `tests/multiline.test.cjs` | 14 条跨行用例 |
| `tests/underline-color.test.cjs` | 9 条下划线颜色用例 |
| `tests/bookmark.test.cjs` | 11 条书签用例 |
| `tests/list-paragraph.test.cjs` | 9 条列表/标题与阅读视图映射用例 |
| `tests/capture-flow.test.cjs` | 10 条快捷条捕获流程用例（含书签在行首、跨列表项的情况） |
| `tests/emphasis.test.cjs` | 6 条行内强调用例 |

## 已知限制

- 阅读视图可以**编辑**已有跨行标注（点标记即可），但**新建**跨行标注要在编辑视图里选词。
  阅读视图的段落映射按「一个渲染段落 = 一行源码」设计，跨行渲染段落暂不支持。
- 表格行不支持跨行标注，会提示改为逐行选择。
- 多行标注在编辑视图的实时预览里是每行一个 widget，看起来是连续的多行划线，不是单一块元素。

## 构建与安装

```sh
node build.mjs                  # 生成 main.js 与 styles.css
node --test tests/*.test.cjs    # 215 条测试（144 条上游 + 15 条跨行 + 9 条下划线颜色 + 11 条书签 + 9 条列表/阅读映射 + 13 条捕获流程 + 6 条行内强调）
```

再复制 `main.js`、`manifest.json`、`styles.css` 到
`<笔记库>/.obsidian/plugins/inkstone-annotations/`，在 Obsidian 里重新加载（`Ctrl+P` → Reload app）
或重新启用插件。`data.json` 与笔记内容不需要改动。

## 与上游的关系

插件市场里的同名插件是 1.2.0，**没有**这些改动。市场升级或用
「检查更新」覆盖 `main.js` 会丢掉跨行支持，需要在本目录重新 `node build.mjs` 并复制回去。
若要长期维护，建议把本文档里的改动作为 patch 提交上游，或把本目录作为独立 fork 发布。

许可证沿用上游 MIT（见 `LICENSE`）。

### 1.2.14 追加
- `selectionSegments` 用 `splitAnnotationRanges` 把选区里已有的 `<u>/<mark>` 标注整段跳过，再对剩余文字生成标注；跨行时每行都做一次。这样「整行选区里夹着老高亮」不再报「包含 HTML 标签」，而是只给未标注的部分加标记，也不会产生嵌套。
- 去掉了 1.2.0 时代「选区与已有标注重叠就拒绝」的硬性拦截；完全落在某条标注内部的选区仍然走「编辑该标注」。

### 1.2.15
- 阅读视图点击标注时新增 `readingContextForMark`：先走严格的 `readingAnnotationContext`，失败（标记尚未打上 `data-inkstone-from`、或偏移是上一版的）就按 `textContent` 在当前快照里找最近的同名记录，因此刚划完马上点也能弹出编辑/删除菜单。
- 点击、右键、回车三条路径都接受未打标的 `mark.inkstone-highlight` / `u.inkstone-underline`；失败写入诊断事件 `mark-click-failed`（含 filePath）。

### 1.2.16
- 修复带行内格式的标注点不开：`record.text` 保留源码（如 `**粗体**`），而阅读视图的 `textContent` 是渲染后的「粗体」，两者不相等导致这类标注从未被打上点击标记。`processReadingSection` / `tagReadingTarget` / `readingContextForMark` / `showAnnotationMenu` 现在统一用 `displayText`（去掉强调标记）比较，`readingTargets` 也存显示文本。
- 「嵌入笔记…」提示现在只在标记确实属于嵌入笔记时出现；同文件里尚未就绪的情况改为「标注尚未就绪，请稍等一秒再点，或重新打开笔记。」。

### 1.2.17
- `displayText` 改为先走 `projectInlineText`（去强调、链接、行内代码、内部链接显示文本），失败再回退到 `stripEmphasis`，并按行处理多行标注。之前只去强调，所以「标注里含链接」时源码文本 `[文字](url)` 与渲染文本 `文字` 不相等，这类标注永远打不上点击标记，点击报「嵌入笔记/尚未就绪」。
- 增加了链接、行内代码、内部链接、多行的 `displayText` 用例和「带链接的标注能被打标并点击」用例。

### 1.2.19（关键修复）
- **真正的根因**：剪藏里有 ``<www.gamepuzzles.com/tlog/tlog2.htm>`` 这类**无协议自动链接**。`isAutolink` 只认 `scheme:` 和邮箱，于是它被当作 HTML 起始标签压栈且永不闭合，`parseAnnotations` 从这里开始再也看不到后面的标注（该笔记 62 条只解析到前 62 条、最大偏移 129041，后面 3 条完全"消失"）。点击自然报「尚未就绪」，选区也被当成 HTML。
- `isAutolink` 现在把 `<...>` 中「无空格、无引号、无等号、含 `.`/`/`/`:`/`@` 且不是裸标签名」的写法都当作自动链接，不再压栈。该笔记解析条数 62 → 65，后面 3 条标注恢复。
- 快捷条在选区命中已有标注时新增「删除标注」按钮，不必再进「更多」菜单。
