# 新作品集版本记录（Changelog）

每个版本的 HTML 也存放在电脑：桌面 / work / Portfolio / new portfolio，文件名为 `新作品集demo_vXX.html`。

## v66 · 2026-12-23
- **内容与 Framer 作品集同步**：
  - SECC：「Early work & research」最后（两张 persona 之后）加入 older client journey map 图和图注。
  - DEWS：开头改为 “I led the product and UX of DEWS…”；My role 改为 “…and I direct the visual decisions”；October 那段改为 “I reworked features and flows…, directed the UI changes…”。
- 修复：看完一个项目再打开另一个时，大卡片现在从顶部开始显示（以前会停在上一个项目的滚动位置）。
- 动效、布局和样式没有改动。

## v65 · 2026-12-16
- **大卡片改成毛玻璃**：和项目小卡片一样半透明 + 背景模糊（72% 不透明、模糊 18px），能透过卡片看到后面飘动的绒毛；卡片外的压暗从 60% 降到 18%。
- 大卡片打开时，后面的其它项目小卡片淡出，避免透过玻璃互相干扰；关闭时再淡入。
- 大卡片里的小标签、图注颜色提亮（#8f98d8 → #aab2ea），保证在毛玻璃上对比度仍达标。

## v64 · 2026-12-16
- **图片存进网站自己的文件夹**：SECC、DEWS 的 17 张图片从 Framer 图床下载到 `assets/projects/`，网站不再依赖 Framer。HTML 必须和 `assets` 文件夹放在一起才能显示图片。
- 视频保持：上线（GitHub Pages）后可直接播放；本地双击打开时显示封面 + 去 YouTube 看的按钮。

## v63 · 2026-12-16
- **去掉光照效果**：大卡片里不再有光束、压暗和文字模糊，点开项目就直接看清全部内容；内容从卡片顶部开始排。
- **视频**：在网站上（GitHub Pages）照常嵌入播放。从电脑本地直接双击打开 HTML 时，YouTube 不允许嵌入播放（会报「错误 153」），所以本地改为显示视频封面 + 「Watch the video on YouTube」链接。
- **对比度（WCAG）**：项目小卡片背景从 55% 不透明提高到 80%，卡片上的小字颜色提亮（#8f98d8 → #aab2ea，「More projects」#7f88b8 → #9aa3dc）；左上角说明和右下角提示加了深色描边阴影并提亮，避免压在亮绒毛上时看不清。

## v62 · 2026-12-16
- **项目大卡片**：在 Projects 页点 SECC 或 DEWS 卡片，卡片从原位置放大成大卡片（Esc、点外面或「← Back to projects」收回到原卡片）。
- **完整项目内容**：把 Framer 作品集（zongyulu.framer.website）里 SECC、DEWS 两个 case study 的文字、图片、排版、YouTube 视频和原型/Demo 链接搬了过来。SECC 里原本隐藏的「Looking back」一节保持隐藏。
- **光照效果**：一束光从大卡片左上角照向中央，光斑和光束会轻微晃动；上下滚动时，离光斑越远的文字和图片越暗、越模糊（最多模糊 2.4px、变暗到 40%）。系统开启「减少动态效果」时，光不晃动、文字不模糊。
- 项目小卡片的公司/年份和 DEWS 简介更新为与 Framer 一致。
- 图片目前直接从 Framer 的图床（framerusercontent.com）加载。

## v61 · 2026-12-14
- 手机端修复；切页时卡片「穿越」转场（当前卡片冲向镜头消失，新卡片从远处飞来）。

## v60 及更早
- 深海绒毛首页、开场光照、潜水器导航、下潜镜头运动等（v45–v60 的 HTML 在同一文件夹里，当时没有逐版记录）。
