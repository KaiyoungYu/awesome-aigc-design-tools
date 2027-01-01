# awesome-aigc-design-tools

Collect great AIGC powered ui ux design tools.

## Create

- [Anyway.Fonts](https://anyway.fm/fonts) — Chinese-first font preview — missing-glyph check, specimen posters, vertical layout, and plain-language OpenType feature lookup.
  > 推荐理由：更贴中文场景的字体预览：查缺字并筛选、中文样张与竖排预览、多字体对比，加上说人话的 OpenType 特性查询。Anyway.FM / JJ Ying 出品。
  > Stack: Web · Pricing: 免费（本机解析字体，不上传；建议 Chrome / Edge）
  > 注意：Safari 读本机第三方字体受限；字体文件不上传服务器。

- [Backgrounds Supply](https://backgrounds.supply) — Handcrafted and AI-generated backgrounds, wallpapers, and gradients for projects, with free browser tools including Gradient Lab.
  > 推荐理由：补网页、演示和产品视觉用的背景与渐变素材，同时带一批浏览器内生成器，比纯图库更适合「直接出图」。按 Create 收主站，不要把单个合集或工具拆开单列。
  > Pricing: 全库一次性 $49（终身访问、含未来更新与商用许可，2026-12-08 /pricing）；部分素材与工具可免费试用；Gradient Lab 免费导出至 1080p，更高分辨率属 Pro
  > 注意：官方名是 Backgrounds Supply；规范 URL 用 https://backgrounds.supply（canonical 与 og:url 均为该地址；https://www.backgrounds.supply 会 301 到 apex）。定价页 2026-12-08 写 2,249 handcrafted backgrounds across 59 collections、One payment of $49，这是当天官方计数与价格，不要写成永久数字。站内另有 Gradient Lab（https://backgrounds.supply/gradient-lab）以及 /tools 下的一批免费背景/渐变生成器；它们属于同一产品，notes 可提及，但不要拆成单独条目。不要把各个 wallpaper 合集页拆开单列。

- [Better Icons](https://github.com/better-auth/better-icons) — MCP server and CLI that search 200k+ icons across 150+ collections and sync chosen icons into your project icons file.
  > 推荐理由：解决 AI 写界面时找不到/乱造图标的问题：按语义搜索多库图标，并可直接写入项目的 icons 文件，和 Lucide、Qing Icon、Hugeicons 这类图标库本身互补。按 Create 收工具，不要收到 Components（Components 留给图标库产品），也不要拆成 Skills。
  > Pricing: MIT 开源免费
  > 注意：官方名是 Better Icons；规范 URL 用源仓库 https://github.com/better-auth/better-icons（better-auth 组织）。许可 MIT。安装可用 npx skills add better-auth/better-icons，或 npm/bun 全局装 better-icons；MCP 用 npx better-icons setup（Cursor / Claude Code / Windsurf 等）。README 写 200,000+ icons、150+ collections，以及 auto-learning 与 sync_icon；这些是文档口径，不要把具体库计数写成永久数字。和已收录的 Lucide / Qing Icon / Hugeicons / Remix Icon 不要合并。2026-12-08 时 GitHub 显示约 1515 star，这是当天计数，不要写成永久数字。

- [Center Stage](https://reactbits.dev/tools/center-stage) — Turn screenshots or screen recordings into device-framed product shots with 3D tilt, depth of field, shadows and typography; export 4K images/video or GIF.
  > 推荐理由：把原始截图/录屏直接变成有景深、设备与光影的发布演示，补齐从界面做到产品展示的最后一步；比纯静态 mockup 更能处理视频和 GIF。
  > Stack: React · Pricing: 免费
  > 注意：ReactBits Creative Tools 的独立产品，正式名称是 Center Stage（不是 Center Satge）。

- [DESIGN:OS Studio](https://github.com/jangtrinh/design-os-studio) — Free native interface design tool that opens and saves .fig files and lets coding agents work on the open file through MCP.
  > 推荐理由：Lets designers edit interface files locally and use coding agents on the same file.
  > Stack: Rust · Pricing: Free; source-available under PolyForm Shield 1.0.0
  > 注意：Free to use; nothing is sold. Source-available under PolyForm Shield 1.0.0.

- [Earshot](https://leonxlnx.github.io/earshot-site/) — Ask a coding agent in plain words for UI and product sound effects; it renders from a 922-design catalogue, including a ready ui set of taps, toggles, notifications and errors.
  > 推荐理由：给 UI 微交互补界面声响的 agent 工具：用自然语言要 tap / hover / toggle / success / error 等，自带 ui 套装与 webm/mp3 sprite 导出，和浏览器里调参的 Sound Lab 互补。按 Create 收，作为一条产品，不要拆成 Skills，也不要放到 Plugins。
  > Pricing: MIT 开源免费；渲染出的音效可商用、无需署名
  > 注意：官方名是 earshot；规范 URL 用 https://leonxlnx.github.io/earshot-site/（仓库 homepage）。源仓库是 https://github.com/Leonxlnx/earshot，作者 Leonxlnx。许可 MIT；文档写明渲染出的音效归渲染者、可商用且无需署名。安装须从 GitHub（PyPI 上的 earshot 是别的项目）：pip install "earshot @ git+https://github.com/Leonxlnx/earshot"；另有 MCP、Claude Code 插件，以及 npx skills add Leonxlnx/earshot。核心对列表读者有用的是 ui 套装（约 17 个界面声）与 agent 工作流；仓库也覆盖游戏/影视 foley，不要写成纯 DAW 或自动配乐产品，也不要和 Sound Lab（https://reactbits.dev/tools/sound-lab）合并。make 走本机 CPU 目录渲染、不加载生成式音频模型；build/listen 会下载 CLAP/AST 等听音模型。2026-12-08 时 GitHub 显示约 6669 star，这是当天计数，不要写成永久数字。

- [Font In Logo](https://www.fontinlogo.com) — Look up which typefaces famous brand logos use, then preview and generate logo-style text in the browser.
  > 推荐理由：查大牌 Logo 用字很直接，还能在站内文字生成器里试同款风格；和 Anyway.Fonts 这类字体预览工具同类，偏「打开就能查/试」而不是字体文件仓库。按 Create 收，不要收到 Fonts（Fonts 分类留给字库与字体服务本身）。
  > Pricing: 查询与预览免费、无需账号；Pro 去水印下载为月付 $9、年付 $29、Lifetime $99（2026-12-08 /pricing）
  > 注意：官方名是 Font In Logo；站点 title 是 What Font Is This Logo? - Famous Brands Logo Fonts - Font In Logo。规范 URL 用 https://www.fontinlogo.com（canonical 与 og:url 均为该地址；https://fontinlogo.com 会 301 到 www）。核心是品牌 Logo 用字查询，另有 /text-generator 文字 Logo 生成器；生成器预览免费但带水印，Pro 提供去水印 PNG / SVG / PDF。FAQ 写明站内字体本身是开源许可，Pro 付的是渲染与导出服务，不是买断字体。页脚可见 Azwedo 相关产品链（含 Modulify、Wonderlist 等），不要和那些产品合并。不要把单个品牌 Logo 页拆开单列。

- [Impeccable](https://impeccable.style) — A design vocabulary for coding agents — steer UI with named commands, review with critique and audit, and catch slop with a deterministic detector.
  > 推荐理由：这是给 coding agent 用的界面设计工具，不是一条提示词。安装后可以用 bolder、critique、audit、polish 等 24 条命令来做和改界面，同时带有不用模型的检测器、Chrome 扩展，以及浏览器里的 live 迭代。按 Create 收，作为一条产品，不要拆成 Skills，也不要放到 Plugins。
  > Pricing: Apache 2.0，免费，无需账号
  > 注意：官方名是 Impeccable；规范 URL 用 https://impeccable.style（文档在 https://impeccable.style/docs）。源仓库是 https://github.com/pbakaus/impeccable，作者是 Paul Bakaus（https://www.paulbakaus.com，@pbakaus）。许可 Apache 2.0，无需账号，安装命令是 npx impeccable install。仓库里有给 Cursor、Claude Code、Codex、GitHub Copilot、Grok Build 等许多 harness 的 skill 和插件发行物，但产品本身不是 Figma / Framer / Sketch 宿主插件，不要收到 Plugins。Skills 分类只收设计类提示词，也不要把这 24 条命令拆开单列。项目从 Anthropic 的 frontend-design skill 发展而来，不要和那个源仓库混淆。CLI 检测器官方写了 62 条确定性规则，不需要 LLM 或 API key；源文件扫描和需要渲染页面的规则（如对比度）范围不同，不要写成所有规则都能在纯源码上跑完。Live mode 只应用于本地 checkout，不要注入已部署站点。安装时遥测默认开启，用于方向目录的学习；可用 npx impeccable telemetry off、DO_NOT_TRACK=1 或配置关闭，关闭后新设计拿不到 catalog directions。项目名、文件、代码和 PRODUCT.md 官方称不会发送。2026-12-05 时 GitHub 显示约 122187 star，这是当天计数，不要写成永久数字。

- [Modulify](https://modulify.ai) — AI platform that turns a prompt into a website or web app with layouts, copy, images, a CMS, database, analytics, and hosting included.
  > 推荐理由：一句话就能生成可编辑、可发布的网站或 Web 应用，自带 CMS、数据库和托管，适合不想自己部署的人；和只导出代码的建站代理、或只拷提示词的库互补。按 Create 收，作为一条产品，不要和 Motionin 合并。
  > Pricing: Free $0（一次性 35 credits、1 个站）；Starter $20/月；Pro $40/月（定价页另有按年计费的 Save 20% 选项）；另有 Enterprise Scale
  > 注意：官方名是 Modulify；规范 URL 用 https://modulify.ai（canonical 为该地址；https://www.modulify.ai 会 301 到 apex）。定价页 2026-12-08：Free 为 forever $0，AI credits 写明 35 credits one time（不是每月刷新），含 Preview / Publish / Database / Storage / Realtime analytics / Free subdomain；Remove Modulify branding、Custom domain、View and export code 在 Free 档为 not included。Starter $20/月、Pro $40/月（页面展示 Billed yearly / Save 20% 的切换）。FAQ 写明站点与内容归用户所有。部分 Motionin 区块详情页有 Free in Modulify 克隆入口，那是跨产品引流，不要把两条合成一条。

- [MotionSites Studio](https://studio.motionsites.ai) — AI website agent that restyles a MotionSites design with your brand, copy, images, and video, then lets you download the finished site code.
  > 推荐理由：同一团队在提示词库之外做的浏览器 AI 建站代理：选定 MotionSites 设计后，用 AI 改品牌、文案和媒体，再下载完整代码，适合不想自己把提示词贴进 Cursor / Claude 的人。
  > Pricing: 2026-12-04 定价页仍显示 Black Friday 49% off；当前月付 Starter $25、Plus $49、Pro $99（划线价 $49/$89/$149）；年付 $250/$490/$990。不含托管和域名。促销结束后价格可能变化。
  > 注意：与 https://motionsites.ai 是同一团队的两个产品，应分开收录，不要合并。套餐中的 Background Studio access 不是库里已有的 ReactBits Background Studio（https://reactbits.dev/tools/background-studio）。官方 FAQ 写明不托管站点、不配置域名；你下载代码并自行托管，网站归你所有。

- [Nothing Design Skill](https://github.com/dominikmartn/nothing-design-skill) — A Claude Code skill that generates UI in a Nothing-inspired design language — monochrome, typographic, and industrial — as HTML/CSS, SwiftUI, or React/Tailwind.
  > 推荐理由：可安装的 agent 设计系统 skill：把瑞士排版、OLED 黑、分段进度条与点阵等 Nothing 风格规则打包成 /nothing-design，适合生成界面，而不是一条可粘贴提示词。按 Create 收技能包，不要塞进 Skills，也不要拆 references 单列。
  > Pricing: MIT 开源免费
  > 注意：官方名是 Nothing Design Skill；仓库 description 写 A Claude Code skill for generating UI in the Nothing design language. Monochrome, typographic, industrial.。规范 URL 用 https://github.com/dominikmartn/nothing-design-skill（无独立产品站；作者个人站 dominikmart.in 不要当本条规范 URL）。作者 dominikmartn（X @dominikmartn）。许可 MIT。安装是把 nothing-design 目录复制到 ~/.claude/skills/（README：git clone 后 cp -r nothing-design-skill/nothing-design ~/.claude/skills/）。触发方式为 /nothing-design 或说 Nothing style；SKILL.md 写明不要对泛用 UI 任务自动触发。包内含 SKILL.md 与 references/tokens.md、components.md、platform-mapping.md；文档写输出可为 HTML/CSS、SwiftUI 或 React/Tailwind，字体栈含 Space Grotesk、Space Mono、Doto。同作者另有 Ocelli、hue、Harp，不要和本条合并。2026-12-08 时 GitHub 显示约 2927 star，这是当天计数，不要写成永久数字。

- [Onlook](https://onlook.com/) — The Cursor for Designers
  > 推荐理由：定位清晰的「设计师版 Cursor」，把 AI 直接嵌进设计制作流程。

- [Shape Magic](https://reactbits.dev/tools/shape-magic) — Logo mark editor using smart shapes, patterns, text or imported SVG with chrome, glass, neon and animated backgrounds; exports SVG, PNG, favicon, video or React.
  > 推荐理由：在浏览器里把几何标记、图案与材质串成一条视觉制作链路，导出不止位图，还有 SVG、favicon 和 React，适合快速做品牌小图形与页面视觉。
  > Stack: React · Pricing: 免费
  > 注意：ReactBits Creative Tools 的独立产品；材质和背景来自 ReactBits 生态，本条聚焦标记编辑与导出。

- [Sound Lab](https://reactbits.dev/tools/sound-lab) — Tune UI and video sounds, including taps, toggles, notifications, risers and whooshes; install via command or export WAV, MP3 or OGG.
  > 推荐理由：为 UI 微交互与演示视频补配乐之外的细节声响：音高、音色、长度和空间都可调，且能直接装进项目或下载通用音频，适合在意手感的设计/前端。
  > Pricing: 免费
  > 注意：ReactBits Creative Tools 的独立产品；不是完整 DAW 或自动配乐产品。

- [SpaceDesign](https://spacedesign.art/) — macOS app that gathers design assets and styles, then uses local agents to recreate prototypes and write PRDs.
  > 推荐理由：把灵感素材、风格提取、原型复刻和需求文档收在本机一处，并可接入 Claude Code、Codex、Cursor、豆包工作等本地 Agent 出稿。
  > Pricing: 素材库免费（新建设计与 PRD 各体验 1 次）；Pro 买断早鸟 ¥99（至 2026-12-15），之后 ¥199，后续版本免费更新
  > 注意：仅 macOS 14+（Apple 芯片与 Intel）。应用暂未公证。数据默认存在本地「文稿/SpaceDesign」，仅在自备 API Key 生成或手动推送飞书时联网。Pro 激活码绑定 1 台 Mac。作者 空格.space（@kongge_space）。安装包与反馈 https://github.com/SpaceZephyr/space-design-releases。旧域名 design.konge.space 为同一产品。

- [Taste Skill](https://tasteskill.dev) — An agent skill that builds company sites with a dealt design system, real photographs, and browser self-checks instead of generic AI landing pages.
  > 推荐理由：给 coding agent 用的站点设计 skill：配色/字体/版式与素材库，再在真浏览器里按多宽度自检边距与空段，适合做落地页而不是再写一条提示词。按 Create 收产品，不要拆成 Skills，也不要放到 Plugins。
  > Pricing: MIT 开源免费；无需 API key
  > 注意：官方名是 Taste Skill；规范 URL 用 https://tasteskill.dev（仓库 homepage）。源仓库 https://github.com/Leonxlnx/taste-skill，作者 Leonxlnx（X @lexnlin）。许可 MIT。当前主技能安装名为 design-taste-frontend：npx skills add Leonxlnx/taste-skill（文档亦写 npx skills add … --skill "design-taste-frontend"）。需要 Node 22+ 与 Chrome/Edge/Chromium；可选 ffmpeg。旧版 taste / redesign / output / soft 等已迁到 taste-skill-classics、imagegen-skills、unlazy 等仓库，不要把它们拆成额外条目。同作者另有 Earshot 与 TasteCode（tastecode.dev 桌面应用），本条只收 Taste Skill，不要合并。不要把作者邮箱写进条目。2026-12-08 时 GitHub 显示约 126907 star，这是当天计数，不要写成永久数字。

- [Texture Lab](https://reactbits.dev/tools/texture-lab) — Style photos, videos or camera input with 160 one-click looks and 75+ stackable animated effects, then export image, video, GIF or a shareable style.
  > 推荐理由：把 ASCII、半调、故障、玻璃等风格素材制作做成可叠加的实时编辑器，不只展示组件而是能直接产出图片/视频/GIF，做不同质感视觉很省事。
  > Stack: React, WebGL · Pricing: 免费
  > 注意：ReactBits Creative Tools 的独立产品；官方页面列有 160 一键风格与 75+ 可叠加动效。

- [UI Design Brain](https://github.com/carmahhawwari/ui-design-brain) — A Cursor skill with best practices, layouts, and anti-patterns for 60+ UI components, plus five style presets for production-grade interfaces.
  > 推荐理由：给 Cursor agent 补组件级设计知识（最佳实践、常见布局、反模式与无障碍要点），并带 SaaS / 极简 / 企业 / 创意 / 数据仪表盘五种方向，适合生成界面时减少「模板感」。按 Create 收技能包，不要塞进 Skills（Skills 只收单条可粘贴提示词），也不要把 60 个组件拆开单列。
  > Pricing: MIT 开源免费
  > 注意：官方名是 UI Design Brain；规范 URL 用 https://github.com/carmahhawwari/ui-design-brain。作者 carmahhawwari。许可 MIT（LICENSE.txt）。安装是把仓库放进 ~/.cursor/skills/ui-design-brain 或项目 .cursor/skills/。核心文件是 SKILL.md 与 components.md；组件数据来源注明 component.gallery。README 写 60 components 与 5 style presets，这是当天文档口径，不要写成永久数字。不要和 Impeccable、Taste Skill 或 UI Skills 目录合并。2026-12-08 时 GitHub 显示约 917 star，这是当天计数，不要写成永久数字。

- [UIZard](https://uizard.io/) — Visualize, communicate, and iterate on wireframes and prototypes in minutes. Empower your product team with AI!
  > 推荐理由：把线框、沟通、迭代压到分钟级，适合产品/设计团队快速对齐界面方案。

- [Variant](https://variant.com/) — An AI design tool that turns an app or site idea into endless visual options you explore by scrolling — more show-me than brief-me.
  > 推荐理由：面向产品与网站的生成式设计探索：输入想法后持续刷出方案，适合找方向和发散视觉，而不是组件库或可粘贴提示词。按 Create 收产品本身。
  > Pricing: 首页可免费浏览与试用；Pricing / Pro 需登录后查看（2026-12-08 未见公开价目表）；服务条款写明有按月或按年的 Paid Services，但未写站内已核对数字
  > 注意：官方名是 Variant；站点 title 是 Variant – Endless designs for your ideas, just scroll；meta description 写 Enter an idea for an app or site and see endless design options just by scrolling.；首页文案另有 Most tools make you explain what you want. Variant just shows you.。规范 URL 用 https://variant.com/；https://www.variant.com/ 会跳到 apex。Terms of Service 写明运营方是 Variant Design, Inc.。首页可公开浏览（Sign up / Sign in 可选）；https://variant.com/pricing、/plans、/pro、/about 在 2026-12-08 会进登录墙，不要把未登录看不到的具体套餐价写成已核对定价。不要和第三方的 variant.com DESIGN.md / variant-skill 复刻包合并，也不要收到 Skills 或 Inspiration。

- [Vitrum](https://usevitrum.com) — Browser-local tool that turns SVG/PNG logos into glass, metal, or colour 3D icons and exports PNG, GLB, or STL.
  > 推荐理由：轮廓自动识别且保留镂空，约 29 种材质预设，一条链路覆盖设计稿 PNG、Web 用 GLB 与打印 STL；全本地、零上手成本，补上「平面标 → 精致 3D 图标」这块空白。
  > Stack: TypeScript, Three.js · Pricing: 免费 / 开源（beta；无账号，文件不出设备）
  > 注意：复杂或低对比 logo 可能描边不稳；不是完整 3D 编辑器，也无批量。开源仓 https://github.com/volkanakyel/vitrum-3d

## Workspace

- [Breatic](https://github.com/orime-org/breatic) — Source-available collaborative creation workspace with shared documents, AI canvases, and project-aware agents.
  > 推荐理由：共享简报、参考素材和画布迭代保留在同一项目中；多人实时协作，Agent 文档改写由人审阅后采用。
  > Stack: TypeScript, React, Yjs, Hocuspocus · Pricing: Breatic Source-Available License 2.0（source-available）
  > 注意：是内容创作工作空间，不是 UI/UX 专用生成器；内部部署按许可允许，存储和模型服务需另行配置、成本另计。

- [Opentu](https://opentu.ai/) — Open-source canvas-first AI workspace that routes multi-model generation, tools, assets, and knowledge in one place.
  > 推荐理由：以画布把多模型生成、工具与素材收进同一工作区，符合 workspace；开源可自托管，适合需要持续执行 AI 创作任务的设计/产品流程；GitHub 仓库现为 ljquan/opentu（原 aitu）。
  > Stack: TypeScript · Pricing: 开源
  > 注意：偏通用 AI 画布工作台，不是 UI/UX 专用创作产品。

## Components

- [Animal Island UI](https://guokaigdg.github.io/animal-island-ui/) — Kawaii React + TypeScript UI kit with a cozy Animal Crossing–inspired design language.
  > 推荐理由：风格统一、组件齐全且带 AI 用法文档，适合做风格化界面练习与快速原型。
  > Stack: React, TypeScript · Pricing: 开源（MIT）
  > 注意：非任天堂官方；仓 github.com/guokaigdg/animal-island-ui。个别文档曾写非商用，以根目录 MIT LICENSE 为准。

- [Background Studio](https://reactbits.dev/tools/background-studio) — Browser editor for tuning ReactBits animated backgrounds, with code, high-resolution image, looping MP4/WebM and shareable-link exports.
  > 推荐理由：不用先读几十个组件文档就能实时调背景，再按需要带走代码或成品素材；做落地页氛围背景时很直接。
  > Stack: React, WebGL · Pricing: 免费
  > 注意：ReactBits Creative Tools 的独立产品；本条不重复收录其父级 ReactBits 组件库。

- [Beautiful UI](https://www.beautifului.dev) — Copy-paste React primitives for AI-native interfaces — thinking traces, streaming answers, approvals, tool calls, and a live agent-chat harness.
  > 推荐理由：面向 AI 应用和对话界面的开源组件库，覆盖思考过程、流式回答、人机确认、工具调用和任务状态等，可用 shadcn CLI 或拷贝源码接入自己的 Agent。和通用后台组件库互补。
  > Stack: React, Next.js, Tailwind CSS v4, TypeScript · Pricing: 免费（MIT）
  > 注意：规范 URL 用 https://www.beautifului.dev（https://beautifului.dev 会跳到 www）。这不是 https://beautiful-ui.dev（Notchset / 含 Pro 方案）那个产品，不要合并或混用数字。许可页写明 MIT，Copyright (c) 2026 Shane Levine；README 写明 Built by Turbo（https://turbodesign.co）。官方仓库 https://github.com/slev12397/beautiful-ui。2026-12-04 的官方 registry https://www.beautifului.dev/r/registry.json 列出 27 项：1 个 foundation、6 个共享 UI 积木、20 个可安装 component。首页画廊还有 Agent Screen，同日未出现在该 registry 索引中。README 提醒 SidebarNav 使用付费图标库 @central-icons-react，npm install 会做许可校验，需配置 CENTRAL_LICENSE_KEY 或自行替换图标。

- [Bencho](https://bencho.dev/) — Live React UI components and micro-interactions you can tune, copy as source, and pull into projects via MCP.
  > 推荐理由：约 158 个可现场调参的 live block（非录屏），免费可直接拷进项目；Pro 用 MCP 让 Cursor/Claude 按需搜块贴代码，对在乎手感的设计/前端很实用。独立作者 Lorenzo Cabra，另有 Finds 画廊、合成 UI 音效、Bench 并排调参画布。
  > Stack: React · Pricing: 部分免费（MIT）；Pro €99/年；Forever €129 买断（全量源码 + MCP）
  > 注意：Free blocks MIT；Pro 另有许可。源码 github.com/cabralorenzo/bencho；MCP 需 Pro key。

- [beUI](https://beui.dev/) — Animated components for React and Next.js (Motion + Tailwind, open source).
  > 推荐理由：动效完成度高、可复制进项目，工程友好，覆盖 Web + Native。
  > Stack: React, Next, Motion, Tailwind, RN · Pricing: MIT + Pro

- [Bloub](https://bloub.meowsora.com/) — React 19 SVG avatar library with flat (BloubBot) and plush (PlushBot) styles, preset shapes, expressions and characters, pointer-following eyes, and state animations like thinking, wink and notify.
  > 推荐理由：专给 AI Agent / 对话助手做动态头像的 React 组件库：改一个 state 属性就能让头像表现为空闲、思考（扁平成三点、毛绒头顶浮点）、眨眼、新消息角标等状态，空闲时视线可跟随鼠标；内置 14 种形状、12 种配色、16 种预设表情和 6 个毛绒角色，支持自定义颜色与表情、扁平动画序列循环和时间线控制；两种风格可按需引入，只装扁平头像时不打包毛绒代码和纹理。附在线 Playground 可实时预览调试。按 Components 收（可直接 npm 安装进项目的 UI / 动效组件），不放 Motion（动效参考片库）。
  > Stack: React 19, TypeScript, SVG · Pricing: 免费 / 开源（MIT，含内置毛绒素材）
  > 注意：官方名 Bloub，npm 包 @meowsora/bloub，安装 npm install @meowsora/bloub。规范 URL 用在线 Playground https://bloub.meowsora.com/（npm homepage 与 GitHub homepage 均为该地址，带尾斜线；不带斜线也能打开）。源码仓 https://github.com/meowsora/bloub（约 101 stars，2026-12-21），npm https://www.npmjs.com/package/@meowsora/bloub。版本：1.0.0 于 2026-12-19 发布（作者帖 https://x.com/meow2149/status/2134229856733020197 ）；之后 2.0.0 / 2.0.1 于 2026-12-20 发布，2.0.2 于 2026-12-21 02:39 ET 发布，是当天 npm latest。许可：1.0.0 为 MIT；2.0.0 把新增的毛绒部分改为 PolyForm Noncommercial 1.0.0；2.0.2 CHANGELOG 写明恢复整个包（含 PlushBot 及纹理）的 MIT 许可，2.0.2 的 LICENSE、npm license 字段与 README 均为 MIT，包内无 LICENSE-PLUSH.md。以后若再改许可，按当时版本同步 pricing。peer 依赖 react ^19.3.1，只支持 React 19；无其他运行时依赖；导出 . 与 ./plush 两个入口，带 TypeScript 类型。这是从 SolidJS 版 Bloub 移植的 React 版本，README 致谢上游 https://github.com/NorbertBodziony/bloub 的 v0.7.0（含 Jérémy Perret 的动画引擎与 Synthetify Labs 的毛绒代码和素材）及 MIT 许可的 v0.7.1 更新；上游 SolidJS 包 @norbert_bodziony/bloub 当前许可为 MIT AND PolyForm-Noncommercial-1.0.0，不要把上游许可写到本条。另有第三方 React 移植 bloub-react（npm，ShunquanWang/bloub-react），不是同一个项目，不要混用。作者移植时去掉了原项目的编辑器和文件导出功能，只保留核心头像组件。不要把作者联系方式写进条目。

- [BoardUI](https://www.boardui.com/) — React + Tailwind v4 design system for dashboards and agentic UIs; CLI/MCP installs editable source components, charts, and Pro templates.
  > 推荐理由：源码落地、shadcn 风格 registry，并专做 agent composer、token meter 与 MCP，适合后台与 AI 产品界面，而不是锁定的 npm 黑盒组件库。
  > Stack: React, Tailwind CSS v4, React Aria, Figma · Pricing: Freemium（基础 MIT 免费；图表 / agent 组件 / 整页模板 Pro）
  > 注意：约 103 组件 + 19 charts + 10 Pro templates；`npx boardui@latest`；MCP https://www.boardui.com/mcp。

- [Dinggao](https://dinggao.design/) — Designer-finalized 60fps WebGL2 liquid-glass and UI motion pieces — play live, then copy single-file HTML and an AI Rebuild Pack into coding agents.
  > 推荐理由：面向 Grok Build / Claude / Gemini / Codex 等 AI 编程工具的「定稿」级 UI 动效库：零依赖单文件 HTML，现场试玩后一键复制源码与 AI 复刻包，适合把液态玻璃与微交互落到产品里。按 Components 收，不要收到 Motion（那是动效参考片库）或 Inspiration（区块提示词库）。
  > Stack: HTML, WebGL2, Canvas · Pricing: 2026-12-08 首页定价：可免费试玩；12 件 Free MIT；月付 $9（优惠码 FIRST5 首月 $4.9）；年付 $39（文案 $3.25/mo · Save 64%）；Founding Lifetime 一次性 $49（划线 $129）。促销与 Founding 名额结束后价格可能变化。
  > 注意：官方名是 Dinggao（中文「定稿」）；规范 URL 用 https://dinggao.design/（og:url 为 https://dinggao.design；https://www.dinggao.design/ 会 301 到 apex）。og/twitter 描述当天写 168 zero-dependency … (12 Free MIT + 156 Pro)，这是当天官方计数，不要写成永久数字；首页 Featured Free 另写 10 curated free pieces，与 GitHub 上 12 件 MIT 开源集不完全同一口径，notes 可区分、不要混成一个固定免费数。免费 MIT 源码仓 https://github.com/VaneAi888/dinggao-ui（作者 Vane / X @VaneAILab）。每件可复制 AI Rebuild Pack 与单文件 HTML，可迁到 React / Vue / Next.js；不要把单个 finals 或开源组件拆开单列。同题材另有 Liquid Glass（https://liquid-glass.glassapp.dev/）等玻璃材质库，本条只收录 Dinggao，不要合并。不要把作者邮箱写进条目。

- [Hugeicons](https://hugeicons.com/) — Large multi-style icon system (60k+; 6k+ free Stroke Rounded) for web, mobile, and Figma, with framework packages and MCP.
  > 推荐理由：体量大、线面与多风格齐全，适合功能图标的状态成组（开/关、展开/折叠等）；和 Lucide、Qing Icon 互补，偏产品完成度与多端交付。
  > Stack: React, Vue, Figma, MCP · Pricing: Freemium（免费 Stroke Rounded MIT；Pro 多风格按席位）
  > 注意：X @huge_icons；仓 github.com/hugeicons/hugeicons。Pro 不可作为可下载模板/开源包再分发。

- [Ingot UI](https://ingotui.com/) — Nine dashboard design systems in Figma and matching React + Tailwind code, with an MCP server so AI agents can build the screens.
  > 推荐理由：9 套来自真实后台产品的设计系统，Figma 约 2724 个组件、其中 2708 个有对齐的 React 19 + Tailwind v4 源码，另有 140 个页面模板；可拷图层、用 CLI 或 MCP 让 Cursor/Claude 按同一套 token 出屏。免费 Loopo 可先试，商用需 Pro 或 Lifetime。
  > Stack: React, Tailwind CSS v4, Figma · Pricing: Loopo 免费（仅个人非商用；30 个代码组件、15 个模板、16395 个描边图标，MCP 每日 50 次）；Pro $59/年；Lifetime $99 买断（付费方案 7 天可退）
  > 注意：免费版不可用于付费产品或客户项目。不可转售或再分发组件库本身。套件页按发版计数为 Figma 2724 / 代码 2708；定价页表格仍写 Figma 2694+。

- [Liquid Glass](https://liquid-glass.glassapp.dev/) — WebGPU React/web/Electron glass surfaces and controls with live physical refraction (Clear/Regular, light/dark)—far beyond CSS blur.
  > 推荐理由：WebGPU 实时物理折射的玻璃材质，拖动时背景像凸透镜扭曲，质感吊打普通 CSS blur；Scene/Surface/Button/Toolbar/Tabs/Menu/Slider 等一整套可落地控件，演示站手感很顶。
  > Stack: React, WebGPU, TypeScript · Pricing: 免费 / 开源（MIT；npm `@glass-sdk/liquid-glass` ~0.0.2）
  > 注意：React 19+；需 HTTPS/localhost + WebGPU；Safari 有已知渲染问题。仓 https://github.com/Glass-HQ/liquid-glass；示例 https://liquid-glass.glassapp.dev/#examples。同题材另有 glassy-liquid（WebGL），本条只收录 Liquid Glass。

- [Lucide](https://lucide.dev/) — Community-maintained open icon toolkit (1600+ SVGs), Feather fork, with official packages across major frameworks.
  > 推荐理由：轻量一致的默认功能图标底座，社区活跃、包生态全；产品里表意优先的系统图标常从 Lucide 起步，再按需换成 Remix / Hugeicons 等。
  > Stack: React, Vue, Svelte, Figma · Pricing: 开源（ISC）
  > 注意：仓 github.com/lucide-icons/lucide；不收录品牌 logo。

- [Qing Icon](https://qingicon.com/) — Free neutral UI icon library (3900+) with line/fill/sketch, React & Vue, Figma plugin, and MCP for AI tools.
  > 推荐理由：中性、光学一致、中英检索，且 MCP 方便 AI 直接找图标出码，适合 AI/云产品界面。
  > Stack: React, Vue, Figma, MCP · Pricing: 开源（Apache-2.0）
  > 注意：Fill 仍在补齐；sketch 仅官网/Figma；开源仓 github.com/asorn/qingicon-open。

- [ReactBits](https://reactbits.dev/) — Animated React components, backgrounds, text and micro-interactions with editable JS/TS and CSS/Tailwind source via copy, shadcn CLI or MCP.
  > 推荐理由：老牌动效库持续上新，也能看到不少新库二次设计的原型；每个组件都提供 JS/TS 与 CSS/Tailwind 四种源码，结合 shadcn CLI/MCP 方便让 AI 按实装选组件；官网视觉也持续迭代。
  > Stack: React, TypeScript, WebGL · Pricing: 个人及商用免费（MIT + Commons Clause；组件本身不可转售或再分发）
  > 注意：Creative Tools 下五个独立产品已分别入库，本条不再重复收录；源码仓 https://github.com/DavidHDev/react-bits。

- [ReactDrops](https://reactdrops.dev/) — React animation and effect components with live previews, editable source, and frequent new drops (incl. Apple Music–style effects).
  > 推荐理由：创意动效更新快，含玻璃/物理等可落地组件，适合想和「AI 同质化界面」拉开差距的站点。
  > Stack: React, TypeScript, WebGL · Pricing: 免费（自定义许可，成品可用）
  > 注意：不可再分发为组件库/模板；仓 github.com/crisjavr/reactdrops。

- [Remix Icon](https://remixicon.com/) — Open-source neutral system icons (3200+) with paired Outlined and Filled styles on a 24×24 grid.
  > 推荐理由：line/fill 成对设计，正好支撑开/关、启用/禁用等状态切换；中性一致、检索友好，也含不少 AI 相关图标。
  > Stack: SVG, React, Figma · Pricing: 免费（Remix Icon License，可商用）
  > 注意：X @remixdesigner；仓 github.com/Remix-Design/RemixIcon；亦有 @remixicon/react。

- [RicoUI Blocks](https://blocks.ricoui.com/) — Stylized animated React + Tailwind CSS 4 components with a strong visual point of view — the halftone 2.5D "Dither Pop" series, optical magnifier, ASCII backgrounds, empty states and preloaders — distributed as copy-the-source or via shadcn Registry URLs.
  > 推荐理由：设计师 Rico 用 AI 设计并开发的风格化动效组件库，主打视觉辨识度强的独立组件，而不是又一套基础控件：Dither Pop（网点波普）系列用深藏蓝粗描边、饱和色块、规则半调网点和左上光源做出实体模型与丝网印刷质感，另有可拖拽的光学放大镜、跟随鼠标起涟漪的 ASCII 背景、空状态插画和网站开场加载动效。组件源码直接复制或用 shadcn CLI 加进项目，不引入 RicoUI 运行时依赖；仓库还开源了 Dither Pop 风格规范 DITHER-POP.md 和可独立使用的视觉提示词 VISUAL-PROMPT.md，方便让 Agent 按同一风格继续设计组件。按 Components 收（可直接放进项目的 UI / 动效组件库），不放 Motion（动效参考片库）。
  > Stack: React, Tailwind CSS 4, TypeScript · Pricing: 免费 / 开源（MIT，可商用，使用或分发时保留版权与许可声明；第三方代码、字体与素材保留各自许可）
  > 注意：官方名 RicoUI Blocks（官网标题 RICOUI / COLLECTION，仓库描述写 Animated React/HTML components、blocks、Templates）。来源：作者 X @ricouii 的长文帖 https://x.com/ricouii/status/2133862201857585167（2026-12-18）。规范 URL 用 https://blocks.ricoui.com/（站点 canonical 与 og:url 均为该地址，带尾斜线）。源码仓 https://github.com/ricocc/ricoui-blocks（MIT，约 96 stars，2026-12-21）。分发方式：官网复制源码，或 npx shadcn@latest add https://blocks.ricoui.com/r/<slug>.json；不发布 npm 包。组件要求 React 与 Tailwind CSS 4，不依赖 shadcn/ui；Motion / GSAP / Three.js 按组件需要引入并在依赖里声明。版本：CHANGELOG 记录 1.0.0 于 2026-11-11 发布，当时 15 个组件；2026-12-21 官网首页与组件列表均为 16 个（新增 Dither Pop 系列的 Celebrate Button），registry.json 另有 1 个内部 lib 项 github-contributions，组件数仍是 16；README 组件表仍写 15 个，以官网为准，数量是当天计数，不要写成永久数字。分类：Dither Pop（Celebrate Button、GitHub Repo、Dither Progress、Flip Switch、File Organizer）、Display（Magnifier、Contribution Graph、Empty States、Kubai Empty States、Social Card）、Buttons（Button、Bell Button）、Backgrounds（ASCII Background）、Preloader（Popin、Clip Image、Step Overlap）。许可：项目自有代码 MIT（LICENSE 版权 2026 Ricocc）；官网自身用到的 TechText / PixelReveal 为 MIT + Commons Clause，不属于分发的组件源码；本地字体 OFL；Kubai Empty States 源码注明视觉灵感来自 Lumno，内嵌 Remix Icon v4.6.0 图标路径为 Apache-2.0。Dither Pop 规范在 docs/dither-pop/，其中 VISUAL-PROMPT.md 是面向 AI 生图的提示词，属于本组件库的配套文档，不要拆成单独的 Skills 条目。作者个人站 ricoui.com 与另一个项目 gradientshub.com 不在本条范围内。不要把单个组件拆开单列，不要把作者联系方式写进条目。

## Fonts

- [Brygada 1918](https://fonts.google.com/specimen/Brygada+1918) — Contemporary revival serif from the Brygada 1918 project — editorial polish under SIL OFL.
  > 推荐理由：有历史渊源又适合现代排版的衬线，做标题、引言和稍正式的英文阅读体验很加分。
  > Pricing: 免费（SIL OFL 1.1；可商用）
  > 注意：Google Fonts 标注 Capitalics、Mateusz Machalski、Borys Kosmynka、Ania Wieluńska、Przemysław Hoffer。许可 SIL OFL 1.1（https://github.com/google/fonts/blob/main/ofl/brygada1918/OFL.txt）。可商用；不可单独售卖字体文件。

- [Figtree](https://fonts.google.com/specimen/Figtree) — Geometric sans by Erik Kennedy — clean UI text with a full italic axis, free under SIL OFL.
  > 推荐理由：比 Inter / Roboto 更新鲜的几何无衬线，字重齐全还带斜体，做站点和产品界面正文很省事；Google Fonts 可嵌可自托管。
  > Pricing: 免费（SIL OFL 1.1；可商用）
  > 注意：设计师 Erik Kennedy（Google Fonts / METADATA）。许可为 SIL Open Font License 1.1（https://github.com/google/fonts/blob/main/ofl/figtree/OFL.txt）。Google Fonts FAQ 明确可商用、可用于 logo（https://developers.google.com/fonts/faq）。不可单独转售字体文件；改名再分发受 OFL 保留名规则约束。本站也提供可变字重。

- [Fontshare](https://fontshare.com) — Free font service from the Indian Type Foundry, offering quality families for personal and commercial use.
  > 推荐理由：ITF 出品的高质量免费字体库，可商用，适合做站点与界面的字体选型和自托管。注意这不是 AIGC 工具，和 Anyway.Fonts（本机字体预览）不是同一类产品。
  > Pricing: 免费（个人与商用；请按家族查看 EULA）
  > 注意：官方公开 API https://api.fontshare.com/v2/fonts 在 2026-12-04 列出 100 个家族；按 API styles 数组合计为 926 个 styles（非官网对外宣传数字）。64 个为 ITF Free Font License（闭源，不可修改或再分发字体文件，第三方需自行从 Fontshare 下载），36 个为 SIL OFL。许可页：https://www.fontshare.com/licenses/ffs-ffl

- [Gambarino](https://www.fontshare.com/fonts/gambarino) — Condensed single-weight headline serif by Théo Guillard on Fontshare — free for commercial use under ITF FFL.
  > 推荐理由：窄幅单字重标题衬线，做大标题和展示排版很有辨识度；和文本衬线搭配时层次清楚。
  > Pricing: 免费（ITF Free Font License / Closed Source；个人与商用）
  > 注意：规范页 https://www.fontshare.com/fonts/gambarino。Fontshare API：license_type=itf_ffl，仅 1 个 Regular static，无 variable；设计师 Théo Guillard，story 亦写明由其设计，页面署名 Indian Type Foundry。许可 ITF FFL（https://www.fontshare.com/licenses/itf-free-font-license）：可商用与自托管；不可修改或再分发字体文件。只有单字重，不适合当长文正文家族。不要并入 Fontshare 总条目。

- [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) — High-contrast transitional display serif by Claus Eggers Sørensen — dramatic headings under SIL OFL.
  > 推荐理由：高对比度展示衬线，做大标题、封面和强调排版效果立刻拉开质感，是换字体里性价比很高的一招。
  > Pricing: 免费（SIL OFL 1.1；可商用）
  > 注意：设计师 Claus Eggers Sørensen。许可 SIL OFL 1.1，Reserved Font Name "Playfair Display"（https://github.com/google/fonts/blob/main/ofl/playfairdisplay/OFL.txt）。可商用；改名再分发受保留名规则约束。偏展示用途，长文正文需另配文本衬线。

- [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) — Geometric sans by Tokotype — originally for Jakarta’s +Jakarta identity, free under SIL OFL.
  > 推荐理由：几何无衬线完成度高，字重与斜体齐全，当代产品站和品牌界面都很常用，是换掉默认系统无衬线的好选择。
  > Pricing: 免费（SIL OFL 1.1；可商用）
  > 注意：Google Fonts 标注 Designed by Tokotype；许可 SIL OFL 1.1（https://github.com/google/fonts/blob/main/ofl/plusjakartasans/OFL.txt）。亦见于 Fontshare（SIL OFL）；规范 URL 用 Google Fonts。可商用；不可单独售卖字体文件。

- [PT Serif](https://fonts.google.com/specimen/PT+Serif) — Transitional text serif from ParaType — compact four-style family under SIL OFL.
  > 推荐理由：经典可读衬线，Regular/Italic/Bold/Bold Italic 四件套够用，适合正文、博客和偏传统的站点气质。
  > Pricing: 免费（SIL OFL 1.1；可商用）
  > 注意：Google Fonts METADATA designer 为 ParaType；OFL 版权页写 ParaType Ltd.，并声明 Reserved Font Names "PT Sans", "PT Serif" and "ParaType"（https://github.com/google/fonts/blob/main/ofl/ptserif/OFL.txt）。可商用；修改后再分发时不得使用保留字体名，除非获得书面许可。标本页未在抓取结果中单独列出个人设计师姓名，故不臆造。

- [Public Sans](https://fonts.google.com/specimen/Public+Sans) — Strong neutral UI sans from the U.S. Web Design System — Libre Franklin–derived, SIL OFL.
  > 推荐理由：专为界面与正文准备的中性无衬线，美国政府 USWDS 出品气质，适合后台、文档和偏「官方产品」的站点。
  > Pricing: 免费（SIL OFL 1.1；可商用）
  > 注意：Google Fonts 标注 USWDS、Dan Williams、Pablo Impallari、Rodrigo Fuenzalida。许可 SIL OFL 1.1（https://github.com/google/fonts/blob/main/ofl/publicsans/OFL.txt）。亦见于 Fontshare（SIL OFL）；规范 URL 用 Google Fonts。可商用；不可单独售卖字体文件。

- [Quicksand](https://fonts.google.com/specimen/Quicksand) — Geometric display sans by Andrew Paglinawan — rounded, friendly, SIL OFL with reserved name Quicksand.
  > 推荐理由：圆润几何无衬线，做轻松一点的标题、品牌和展示排版很出效果，成本几乎为零。
  > Pricing: 免费（SIL OFL 1.1；可商用）
  > 注意：设计师 Andrew Paglinawan。许可 SIL OFL 1.1，且声明 Reserved Font Name “Quicksand”（https://github.com/google/fonts/blob/main/ofl/quicksand/OFL.txt）。可商用；修改后再分发时不得使用保留字体名，除非获得书面许可。亦见于 Fontshare（SIL OFL）；规范 URL 用 Google Fonts。

- [Rubik](https://fonts.google.com/specimen/Rubik) — Soft geometric sans with rounded terminals — approachable UI and display text under SIL OFL.
  > 推荐理由：圆角几何无衬线，亲和力强，适合产品界面、标题和稍轻松一点的品牌感，又不至于太卡通。
  > Pricing: 免费（SIL OFL 1.1；可商用）
  > 注意：Google Fonts 标注设计者 Hubert and Fischer、Meir Sadan、Cyreal、Daniel Grumer、Omaima Dajani。许可 SIL OFL 1.1（https://github.com/google/fonts/blob/main/ofl/rubik/OFL.txt）。可商用；不可单独售卖字体文件。

- [Satoshi](https://www.fontshare.com/fonts/satoshi) — Modernist grotesk/geometric sans by Deni Anggara for ITF — popular free commercial face on Fontshare.
  > 推荐理由：现在很常见的高质量免费商用无衬线，现代感强，适合品牌、编辑排版和落地页；字重从 Light 到 Black 并带斜体与可变版。
  > Pricing: 免费（ITF Free Font License / Closed Source；个人与商用）
  > 注意：规范页 https://www.fontshare.com/fonts/satoshi；Fontshare story 写明 Deni Anggara 为 Indian Type Foundry 设计，API license_type=itf_ffl。许可同 ITF FFL（https://www.fontshare.com/licenses/itf-free-font-license）：可商用与自托管，不可改字、不可再分发字体文件，第三方须自行从 Fontshare 下载。不要并入 Fontshare 总条目。

- [Switzer](https://www.fontshare.com/fonts/switzer) — Neo-grotesk sans from Fontshare / Indian Type Foundry — 18 static styles plus variable, free for commercial use.
  > 推荐理由：经典 neo-grotesk 气质，字重与斜体很全，换掉 Inter 做站点与界面标题/正文都很稳；Fontshare 独家闭源免费家族。
  > Pricing: 免费（ITF Free Font License / Closed Source；个人与商用）
  > 注意：规范页 https://www.fontshare.com/fonts/switzer；Fontshare API 标 license_type=itf_ffl，设计师 Jérémie Hornus，页面署名 Indian Type Foundry。许可：ITF Free Font License（https://www.fontshare.com/licenses/itf-free-font-license）明确可个人与商用、可自托管于自有站点/应用；不可修改字体、不可把字体文件再分发给客户或第三方（对方需自行从 Fontshare 下载并同意 EULA），也不可在 SaaS/设计工具里作为可选字体提供给外部用户。不要把本条并入 Fontshare 总条目。

- [Work Sans](https://fonts.google.com/specimen/Work+Sans) — Early-grotesque-inspired sans by Wei Huang — screen-optimized mid weights under SIL OFL.
  > 推荐理由：偏早期 grotesque 的无衬线，中等字重适合屏幕正文，极端字重适合标题，做产品站和文档界面都很实用。
  > Pricing: 免费（SIL OFL 1.1；可商用）
  > 注意：设计师 Wei Huang（Google Fonts METADATA）。许可 SIL OFL 1.1（https://github.com/google/fonts/blob/main/ofl/worksans/OFL.txt）。亦见于 Fontshare（Open Source / SIL OFL）；本条以 Google Fonts 标本页为规范 URL。可商用；不可单独售卖字体文件。

- [Zodiak](https://www.fontshare.com/fonts/zodiak) — Sturdy serif family from Fontshare / ITF — text-friendly mid weights plus display extremes, free commercially.
  > 推荐理由：衬线结构扎实，中间字重可跑正文，极端字重适合标题，英文站点换衬线时很能抬气质。
  > Pricing: 免费（ITF Free Font License / Closed Source；个人与商用）
  > 注意：规范页 https://www.fontshare.com/fonts/zodiak（apex 与 www 均可打开）。Fontshare API：license_type=itf_ffl，category=Serif，12 static + 2 variable；设计师列表 Jérémie Hornus、Gaetan Baehr、Jean-Baptiste Morizot、Alisa Nowak、Theo Guillard，页面署名 Indian Type Foundry。许可 ITF FFL（https://www.fontshare.com/licenses/itf-free-font-license）：可商用与自托管；不可修改或再分发字体文件；第三方须自行从 Fontshare 下载。不要并入 Fontshare 总条目。

## Motion

- [60fps](https://60fps.design/) — Curated library of real app interaction shots you can slow-play, copy as prompts, and hand to AI agents via MCP.
  > 推荐理由：从 499 款一流 App 里收录约 2150 条真实交互动效，播放器可慢放到 0.25x 看细节，shot 页可直接 Copy prompt；另有独立 MCP，能把动效拆解和按时序生成的 SwiftUI 交给 Cursor/Claude。适合做动效研究和给 AI 代理真实参考，而不是凭感觉猜时长。
  > Pricing: 可免费浏览；PRO $15/月或 $150/年（筛选、storyboard、snippets 等）；MCP 另购 $29/月或 $69/季
  > 注意：MCP 为独立订阅，不包含在 2026-09-12 之后购买的 PRO 里。此前购买的 PRO key 在订阅有效期内仍可用于 MCP。描述与动效拆解由模型读视频生成，官网提醒需自行核对。

- [Motion Reference](https://motion-reference.takayustudio.jp/) — Takayu Studio's motion and easing dictionary — look up feel by name, speed, and easing, then copy CSS, AE recipes, and minimal code.
  > 推荐理由：把大量动画缓动按名称/速度/手感拆开查，可直接拷 CSS 缓动值、AE 配方和最小实现；告别凭玄学调参。作者 Takayu（takayustudio.jp）。
  > Stack: CSS, After Effects · Pricing: 免费
  > 注意：日文站；另有 3D 缓动参考 takayustudio.jp/3d-motion-reference。

- [Shaders](https://shaders.com/) — Declarative WebGPU visual effects for React, Vue, Svelte, Solid and JS — fluid gradients, liquid metal, cursor particles, and more.
  > 推荐理由：把流体渐变、液态金属、光标粒子等难啃的 GPU 效果收成声明式组件，引进就能跑；官网可在线调参导出，AI/MCP 也能直接装进项目，适合把产品官网质感拉高。
  > Stack: WebGPU, React, Vue, Svelte, Solid · Pricing: 核心 MIT 免费（npm + 编辑器导出）；Pro $199/年（预设库 / sections / MCP）
  > 注意：GitHub shader-effects-inc/shaders；引擎与框架绑定 MIT；Pro 预设/MCP 另计。需 WebGPU 浏览器。

- [Trail Cursor (Cursify)](https://cursify.ui-layouts.com/components/trail-cursor) — React trail/cursor effect component.
  > 推荐理由：轻量鼠标拖尾交互，含 reduced-motion，适合 toolsite/动效参考。

## Inspiration

- [CTA.gallery](https://cta.gallery) — Curated gallery of call-to-action designs — buttons, forms, pricing modules, signup sections, and more — for conversion-focused inspiration.
  > 推荐理由：专门收集网站 CTA 的灵感图库，覆盖按钮、定价模块、注册表单、弹窗等转化组件，做落地页或营销页时很适合对照参考。
  > Pricing: 免费浏览；可投稿
  > 注意：官网未公布作品总数。2026-12-04 的 sitemap 中有 523 个 /cta/{slug} 详情页，这是 sitemap 计数，不是官方宣传数字。规范 URL 用 https://cta.gallery（会跳到 www）。创始人 Salim Lunat 在 About 页写过受到 footer.design 启发，但本条与 Footer 仍是两个独立站点，不要合并。

- [Curated](https://curated.design/) — Hand-picked gallery of live websites and landing pages, tagged by industry and style, with each site cut into sections and written up as a design.md for coding agents.
  > 推荐理由：人工逐个审核已上线的网站并按行业与风格归档，每条都跳转到真实站点；Pro 把落地页拆成 hero、定价表、FAQ 等区块，并为每个站点写 design.md（颜色、字体、字号阶梯、间距、圆角、动效），还能通过 MCP 交给 Claude Code / Cursor / Codex 先找参考再写代码。适合做网页与落地页时找真实参考。
  > Pricing: 浏览免费；Pro $9/月或 $90/年（区块库、每个站点的完整 design.md、MCP、无限收藏与高级筛选）
  > 注意：官方名是 Curated；站点 title 是 Web design inspiration from real, live websites — Curated，由 Craftwork 团队制作。规范 URL 用 https://curated.design/（canonical 与 og:url 均为该地址，带尾斜线）；https://www.curated.design/ 会 302 到 apex。首页 2026-12-08 写 2,940 websites，这是当天计数，不要写成永久数字。定价页写浏览免费；Pro $9/月或 $90/年（年付折合 $7.50/月，Save 17%），含区块库、design.md 全文、MCP、无限收藏与高级筛选；免费会员可解锁任意两个区块的 prompt、图片与 tokens。MCP 为 https://curated.design/api/mcp/，需 Pro，另有配套 SKILL.md。Store 卖 Craftwork 的 Framer 模板，是站内商店，不要拆开单列。新站投稿当天显示暂时暂停。定价 FAQ 里的投稿支持邮箱不要写进条目。不要和 One Page Love、DesignPrompts、CTA.gallery 合并。

- [Designeer](https://designeer.xyz/) — Hand-curated catalogue of design inspiration, UI/motion resources, tools, and portfolios for designers and developers.
  > 推荐理由：手挑的设计工程师向目录——灵感站、UI/动效/字体资源、工具与作品集（数百条量级），缺灵感时翻一圈很管用；站内也收录 Agents/MCP 相关工具。
  > Pricing: 免费浏览
  > 注意：目录本身不是 MCP 服务；MCP/agent 是站内收录的一类资源。designeer.org 为相关内容域。

- [DesignPrompts](https://designprompts.dev/) — A free landing-page Builder that pairs page templates with visual Looks, then copies a full prompt for your coding agent — with Pro adding LandingKit React blocks and Premium Gallery Systems.
  > 推荐理由：面向 coding agent 的落地页风格与提示词生成站：同一套模板数据换不同 Look 预览，再复制完整提示词。按 Inspiration 收站点本身，不要把单个 Look / 模板拆进 Skills，也不要收到 Create 或 Components。
  > Pricing: 免费使用 Builder（无需注册）；Pro 订阅含 LandingKit 与 Premium Gallery（年付 $180 或季付 $60，站内定价页 2026-12-08）
  > 注意：官方名是 DesignPrompts；站点 title 是 DesignPrompts；meta description 写 Choose a landing-page template and a look, preview the result, then get a prompt for your coding agent. Free to use, with no sign-up.；h1 口径是 Choose a design. Get the prompt.。规范 URL 用 https://designprompts.dev/（og:url 带尾斜杠）；https://www.designprompts.dev/ 会 308 到 https://designprompts.dev/。About 写明由 Kenneth Wang 制作；页脚/法律材料可见 Mellow Studios LLC。免费 Builder：站内标 Page template (12) 与 Look (48)（当天计数，不要写成永久数字），可预览后复制提示词，无需注册。Pro 另含 LandingKit（21 styles 的 React/Tailwind 组件，经 shadcn CLI 安装）与 Premium Gallery Systems（完整落地页工程、资源、设计规则、提示词与 agent skills）；定价页 2026-12-08 写年付 $180 或季付 $60，另有按月展示 $15。法律页在 /privacy 与 /terms。不要把各 Look、模板或 LandingKit 风格拆成 Skills / Components 条目，也不要和 Visual Skills、UI Skills 合并。

- [Footer](https://www.footer.design) — Curated gallery of website footer inspiration, sortable by type and style.
  > 推荐理由：专门收集网站页脚的灵感图库，可按类型和风格筛选，做站点收尾或对照页脚结构时很直接。
  > Pricing: 免费浏览
  > 注意：官方品牌名是 Footer；首页 H1 也写过 Footer Design。官网未公布作品总数。2026-12-04 的 sitemap 中有 776 个 /sites/{slug} 页面，这是 sitemap 计数，不是官方宣传数字。https://footer.design 会跳到 www。Info 页：https://www.footer.design/info。与 CTA.gallery 相关但相互独立，不要合并。

- [HUMAN.md](https://www.human-md.ai/) — A working manifesto on what humans still bring to creative work in the age of AI, staged as a scrollable, animated website.
  > 推荐理由：不是工具也不是灵感图库，而是一份可以慢慢逛、把玩的互动宣言站点，本身完成度很高，适合作为设计师的审美和叙事参考。
  > Pricing: 免费浏览
  > 注意：规范 URL 用 https://www.human-md.ai/（https://human-md.ai 会 308 跳到 www；站点 canonical 与 og:url 也是 www）。官方名是 HUMAN.md，作者 Briana (Mazzio) May，页面日期 APR 28, 2026。站点自称 a working manifesto / notes-to-self，不是课程或作品集索引。免费浏览，未见定价页或付费墙。

- [Iconly](https://iconly.design) — Curated inspiration library of real app, game, and web app icons you can browse and filter by category, style, and color.
  > 推荐理由：专门收真实产品图标的灵感库，做 App 图标或品牌符号时可对照风格与配色；不是可下载商用的图标包。按 Inspiration 收，不要放到 Components（Components 留给 Lucide、Remix Icon、Hugeicons 这类可交付图标系统）。
  > Pricing: 可免费浏览前 30 个图标；Iconly Pro 解锁全部库，2026-12-08 定价页默认年付档为 $39/年（页面写 Just $3.25/mo，较月付省 35%；另有 Monthly 切换）
  > 注意：官方名是 Iconly；站点 title / meta 写 Browse app, game & web icons，并自称 2,600+（2026-12-08 的对外口径，不要写成永久精确总数；用户材料里的 2,400+ 以官网为准）。规范 URL 用 https://iconly.design（canonical 为 https://iconly.design/）。页脚写明 All icons are the property of their respective owners, shown for editorial and educational purposes，因此不要把它写成可商用图标下载站，也不要收到 Components。可按 Apps / Games / Web Apps 以及分类、颜色筛选。右下角可能出现 Modulify 推广徽章，那是托管/推广位，不要和 Modulify 产品条目混淆或合并。

- [Inspora](https://www.inspora.design) — A curated archive of recent visual design inspiration — websites, product UI, logos, app icons, and other creative work — with creator profiles you can browse and save to.
  > 推荐理由：这是一个策展过的设计灵感墙，覆盖网页、产品界面、标识和视觉案例，适合找参考时翻看，而不是某一个设计师的个人主页。按 Inspiration 里的灵感目录来收，链到首页，不要把作品拆开单列，也不要收到 Portfolios。
  > Pricing: 免费浏览
  > 注意：官方名是 Inspora；站点 title 是 Design, Website & Logo Inspiration | Inspora。h1 写 Inspora is a curated archive of recent visual design inspiration and creative work。规范 URL 用 https://www.inspora.design（站点 canonical 与 og:url 均为该地址，不带尾斜线；https://www.inspora.design 无尾斜线返回 200）。https://inspora.design 与 https://inspora.design/ 会 308 跳到 www。http://inspora.design/ 在 2026-12-07 返回 500，只用 https。导航分类有 Web、Branding、Product、Motion、Illustration、3D、Print，另有 Latest / Featured 以及 /websites、/logos。浏览首页不需要账号；登录后可收藏灵感并管理创作者主页（Clerk 认证，可选连接 X 或 Google）。隐私政策写明当支付功能可用时由 Stripe 处理结账，但 2026-12-07 未见对外写明的本站定价方案；首页出现的「10% OFF Pro」是赞助位 affectUI 的优惠，不要写成 Inspora 自己的 Pro 方案。不要把目录里的作品或创作者主页拆开单列。

- [Layers](https://layers.to/) — A design community for browsing and saving UI, product, and brand work from other designers, with topic feeds for components and patterns.
  > 推荐理由：设计师社区与灵感站，可按主题（如 Mobile UI、Dashboard、Templates）翻看组件与界面参考，适合找灵感时刷稿，而不是某一位设计师的个人主页或可安装的 agent 工具。按 Inspiration 收目录本身，链到首页。
  > Pricing: 免费浏览与加入；另有 Layers Plus 订阅（站内有 Plus 相关入口，2026-12-08 未见独立 /pricing 页）
  > 注意：官方名是 Layers；站点 title 是 Layers | A home for designers；tagline / meta 写 A home for designers、Explore the latest design layers from the community。规范 URL 用 https://layers.to/（og:url 带尾斜杠）；https://www.layers.to/ 会 301 到 https://layers.to/。创始人 Liam McCabe，About 写明 2022 年启动，面向设计师与 maker，可分享进行中或完成的作品、关注、反馈，并有 /jobs。浏览与注册免费；另有 Layers Plus（站内有 Plus badge / 相关资源），2026-12-08 访问 /pricing 为 404，不要把第三方评测里的具体月费写成站内已核对定价。/topics 提供按主题聚合的灵感（当天可见 mobile-ui、dashboard、templates、bento-grid、hero-section 等约 50 个主题 slug），适合按组件类型找参考，不要把主题页或单个设计师作品拆成 collection / Portfolios。法律页在 /legal/privacy-policy 与 /legal/terms-and-conditions。不要和 Dribbble、Behance、Inspora、Topinspo 合并。

- [Mobbin](https://mobbin.com) — UI & UX design reference library of shipped mobile and web app screens, flows, and animations, searchable by pattern, with an MCP for AI agents.
  > 推荐理由：收录大量已上线 App 和网站的真实截图、流程与动效，可按界面模式（onboarding、paywall 等）检索，适合做产品 UI 前做设计调研；MCP 可让 Cursor、Claude 等代理直接取参考。是应用界面灵感的头部库。
  > Pricing: 免费有限（Apps / Sites 有限，Flows、Animations、Search 不含）；Pro 年付折合 ¥1,500/月；Team 年付折合 ¥2,400/人/月；MCP 仅 Pro / Team（日本地区显示价，2026-12-08）
  > 注意：官方名是 Mobbin；站点 title 是 Mobbin — UI & UX design inspiration for mobile & web apps。规范 URL 用 https://mobbin.com（canonical 为 https://mobbin.com，og:url 为 https://mobbin.com）；https://www.mobbin.com/ 会 308 到 apex。首页写 over 600,000 shipped screens，这是官方口径，不要写成永久精确总数；首页写 2018 年始于 Jiho 的 Dropbox 截图文件夹。定价页按访问地区显示日元：Pro ¥1,500/月（年付，年费 ¥18,000；季付 ¥6,750）、Team ¥2,400/人/月（年付，年费 ¥28,800；季付 ¥10,800）、Enterprise 定制；Finance+ 为 Team/Enterprise 的附加项（年付 ¥718,200/年，折合 ¥59,850/月）。其他地区可能显示美元等其他币种，不要把日元写成全球统一价。免费档：Apps/Sites 有限、不含 Flows/Animations/Search、收藏最多 3 个。MCP 仅 Pro 与 Team。不要和 60fps（Motion，App 动效）合并。

- [Motionin](https://www.motionin.design) — Premium library of physics-based, cursor-responsive web sections — copy each section's prompt and spec into an AI coding tool to rebuild it.
  > 推荐理由：面向 Claude Code、Codex、Cursor 等 AI 编程工具的付费动效区块提示词库，每个区块附好 prompt 和 spec，复制即可做出同款；和只做静态灵感收藏的站、以及整站级提示词库 MotionSites 互补。按 Inspiration 收，不要收到 Motion 分类或 Skills。
  > Pricing: 2026-12-08 的 /pricing：月付 $9（每月解锁 3 个区块，已解锁的可保留）；Lifetime 创始价 $99 一次（文案写 Founding rate — $149 after Sunday, December 13）；另有 Motion Club 代建服务（与本条库分开）。促销或创始价结束后价格可能变化。
  > 注意：官方品牌名是 Motion（application-name / 定价页标题均为 Motion），域名是 motionin.design；条目名用 Motionin，避免和仓库的 Motion 分类撞名。规范 URL 用 https://www.motionin.design（canonical 与 og:url 均为该地址；https://motionin.design 与 www 在 2026-12-08 均返回 200，不要随便改）。定价页当天写 all 54 sections / 54 sections and counting，这是当天官方口径，不要写成永久数字。页面数据里约 9 个区块标 isFree，其余付费；不要把免费数量写成固定总数。每个区块详情页可 Copy Prompt，并常有 Free in Modulify 链到 Modulify 模板；与 Modulify（https://modulify.ai）相关但相互独立，应分开收录，不要合并。需要外部 AI coding tool 粘贴提示词，本站本身不代写代码（代建是 Motion Club，不要并进本条）。不要把单个 gallery 区块拆开单列。

- [MotionSites](https://motionsites.ai) — Library of 1,000+ cinematic website templates, 3D sites, and video backgrounds delivered as prompts you copy into AI coding tools.
  > 推荐理由：面向 Lovable、Cursor、Claude、v0 等 AI 编程工具的电影感 3D 网站提示词和图库，复制即可生成整站起点，和只做静态灵感收藏的站点互补。
  > Pricing: 2026-12-04 的 /unlimited 仍显示 50% off；当前 3 个月 $129（每天 3 次复制的公平使用）、年付 $279、终身 $399（划线价 $759）。另有 2/5/10 次下载的 prompt packs，页面默认显示 $49。促销结束后价格可能变化。
  > 注意：官方对外口径是 1,000+ templates / 3D sites / video backgrounds（首页 meta，2026-12-04），不要写未核对的精确目录总数。与 MotionSites Studio（https://studio.motionsites.ai）是同一团队的两个产品：本条是复制到外部工具使用的提示词库，Studio 是浏览器里代为改站并导出代码的 AI 代理，应分开收录，不要合并，也不要做成 skill 或 collection。Yearly 和 Lifetime 含 $10 Studio credits。运营者在页脚写明为 Viktor Oddy, sole trader。

- [on.design](https://on.design) — Invite-only designer community and gallery where members share work, follow peers, and browse UI, branding, and web design posts ranked by the community.
  > 推荐理由：设计师社区和公开灵感画廊合在一处，适合看同侪作品与趋势；邀请制、偏社交，但仍可作为 Inspiration 参考源。用户明确要求收录。按 Inspiration 收，链到首页，不要把成员主页拆开单列，也不要收到 Portfolios。
  > Pricing: 首页可浏览公开画廊；深度功能需登录或邀请，未见对外公布的订阅定价
  > 注意：官方名是 on.design；About 页写 Design, together — again，运营者写明 Operated by Charles Patterson, trading as on.design。规范 URL 用 https://on.design（canonical 与 og:url 均为该地址）。首页 Gallery 可公开浏览；Request invite / Sign in 后才能用社区功能，/discover 会跳到登录页。本站与 Godly / Recent 无关：Godly 的继任站是 Recent（https://recent.design），不要声称 godly.website 并入 on.design。不要把站内设计师个人页拆进 Portfolios。

- [One Page Love](https://onepagelove.com) — One-page website inspiration gallery running since 2008, with page sections, typefaces, templates, and an MCP that lets AI agents study real sites and sections.
  > 推荐理由：2008 年起人工挑选的单页网站灵感库，可按类别、风格、平台、技术筛选，另有按区块（social proof、testimonials、pricing 等）拆分的参考和字体索引；MCP 让 Claude Code / Codex / Cursor 检索真实网站与区块截图再做设计。做落地页、单页站时是老牌参考源。
  > Pricing: 灵感库免费浏览；模板单独售卖（有免费和付费，首页可见 FREE 到 $39）；MCP 测试期免费、无需账号
  > 注意：官方名是 One Page Love；站点 title 是 One Page Love — One Page Website Inspiration and Templates。规范 URL 用 https://onepagelove.com（canonical 与 og:url 均为该地址，不带尾斜线）；https://www.onepagelove.com/ 当天返回 525，不要用 www。About 页写 2008 年 3 月由 Rob Hope 上线；2026 年 7 月被 Some Studio 收购（负责人 Piet Terheyden）。API 页写 20,000+ curated sites going back to 2008，这是官方口径；API 仍在开发，beta 访问需登记邮箱。MCP 页写 currently free during beta、无需 One Page Love 账号或 API key、有频率限制。模板市场有免费与付费模板，这是第三方/自有模板售卖，不要把模板拆开单列。不要和 Curated、DesignPrompts、CTA.gallery、Footer 合并。

- [perfolios](https://directoryyy.com) — A hand-picked directory of designer, developer, and studio portfolio sites, filterable by style, for inspiration.
  > 推荐理由：这是一个精选作品集导航站，按风格收录设计师、开发者和工作室的个人站，适合找灵感时翻看。它不是某一个设计师的个人主页，按 Inspiration 里的灵感目录来收，链到首页。
  > Pricing: 免费浏览
  > 注意：官方品牌名是 perfolios，域名是 directoryyy.com；JSON-LD 把 directoryyy、perfolios.、directoryyy.com 列为别名。规范 URL 用 https://directoryyy.com（https://www.directoryyy.com 无法正常打开）。首页文案写 353 portfolios and counting；2026-12-04 的 JSON-LD ItemList 也是 353 条，这是当时的官方计数，不要写成未核对的 309 或把 353 写成固定总数。风格筛选为 All、Minimal、Thoughtful、Playful、Creative、Showcase；Minimal 只是其中一个筛选（当天页内数据为 76 条），不要把整站写成只收极简站。浏览免费，未见定价页或付费墙。投稿入口在首页 “Know one that belongs here? / submit it”，没有独立 /submit 页。有赞助位（当天展示 Kobra）。页脚写 curated by shawn，X 为 @zzzzshawn，作者站是 https://shwn.design；Shawn 本人的作品集也在目录里，不要和本条合并。也不要把目录里的站点拆成 collection，或逐条收进 Portfolios。

- [Rebrand Gallery](https://www.rebrand.gallery) — Curated reference library of rebrands and brand identities, with reveal videos, brand bentos, and shots filterable by industry, style, typeface, color, and studio.
  > 推荐理由：专门收品牌重塑与品牌识别案例，配有品牌发布视频、bento 拼版和大量 shots，可按行业、风格、字体、颜色、工作室筛选，适合做品牌、logo、视觉识别时找参考；另有 MCP 可在 Claude / ChatGPT / Cursor 里检索品牌参考（需 Pro）。
  > Pricing: 免费账号可浏览 intro 与 bento、每天 200 张 shots、搜索结果有限；Pro 月付 €7，年付 €59（折合 €4.92/月）；Teams 页显示 €6.25/席位/月（2026-12-08）
  > 注意：官方名是 Rebrand Gallery（品牌简称 Rebrand）；站点 title 是 Rebrand Gallery — Rebranding Examples & Brand Identity Inspiration。规范 URL 用 https://www.rebrand.gallery（canonical 与 og:url 均为该地址，不带尾斜线）；https://rebrand.gallery/ 会 308 到 www。About 页写由 Sahkyo 于 2023 年 7 月创办。定价页 2026-12-08 默认年付视图：Free €0；Pro €4.92/月；Teams €6.25/席位/月（3 席起）。页面数据中的 Stripe 价格为 Rebrand Pro 月付 €7、年付 €59，另有月付 €2 与年付 €20 两档价格，页面未标明对应哪一档（FAQ 提到 early Legacy plan），不要写进定价。年付标 -30%。定价页计数 855 brands、16,639 shots，这是当天计数。投稿免费，入选后收费 €99 获得永久展示位（这是投稿展示费，不是订阅）。MCP 地址 https://mcp.rebrand.gallery/mcp，FAQ 写明搜索需要 Rebrand Pro。不要把投稿联系邮箱写进条目。

- [Recent](https://recent.design) — Daily curated design inspiration feed spanning websites, interfaces, branding, motion, and more — plus Tools, Skills, and Jobs directories on the same site.
  > 推荐理由：每天更新的设计灵感合集，开工前刷几分钟找方向很方便；覆盖面比只收网站的图库更广，也和 Inspora、Topinspo 这类灵感站互补。按 Inspiration 收，链到首页，不要把站内 Tools 或 Skills 子目录拆开单列。
  > Pricing: 免费浏览（靠赞助与招聘位）
  > 注意：官方名是 Recent；站点 title 是 Recent — Design Inspiration。规范 URL 用 https://recent.design（canonical 与 og:url 均为该地址，不要用 www）。Info 页写明 Recent also takes the place of Godly；https://godly.website 会 301 到 http://recent.design/?ref=godly，因此 Godly 的继任站是 Recent，不要写成并入 on.design。导航另有 Launch Videos、Websites、OG Images、App Screenshots、App Icons、Resources、Tools、Skills、Jobs；/skills 与 /tools 是同一产品下的目录，不要拆开单列，也不要收到 Skills 或 Create。浏览首页不需要账号；登录后可收藏、投稿等。赞助与招聘位是站点变现方式，不要写成付费墙。

- [Stringers Design Skill Library](https://stringers.io/skills/) — A library of open-source design Skills for Claude Code, Cursor, and Codex, each tested on the same brief with and without the Skill, with side-by-side previews, a "worth installing" shortlist, and a public list of Skills excluded after testing.
  > 推荐理由：Stringers 做的开源设计 Skill 实测目录：每个 Skill 用同一需求、同一模型分别「装」与「不装」各跑一次，截图或录屏左右对照，按值得装、看场景备选、实测排除分级，覆盖 UI 与网页、滚动与动效、3D / WebGL、视频与 Remotion、幻灯片、图解、品牌与海报。适合给 Agent 挑设计 Skill 前先对照实际效果、避开装了反而变差的项目。与 Visual Skills、UI Skills 一样按 Inspiration 收目录站本身，不放 Skills（只收可粘贴提示词），也不把库内 Skill 拆开单列。
  > Pricing: 免费浏览、筛选与预览，免登录；awesome-tested-design-skills 仓库（列表、生成脚本与内置 find-design-skills Skill）MIT 开源
  > 注意：官方页面名是「设计 Skill 库」，英文页叫 Design Skill Library；中文 title 是「设计 Skill 库 · 978 个开源设计 Skill 逐一实测 · 什么值得做」，英文 title 是 Open-Source Design Skills · 978 Tested Hands-On with Before/After · Stringers。规范 URL 用 https://stringers.io/skills/（canonical 与 og:url 均为该地址，带尾斜线）；不带斜线的 /skills 会 308 到 /skills/，英文版在 https://stringers.io/en/skills/（hreflang x-default）。来源短链 https://t.co/w6wDv1gsx9 跳到 https://stringers.io/skills/?utm_source=x&utm_campaign=skills_pure_v6_60fps_1218，不要带 utm 参数。与已收录的 Stringers Styles（https://stringers.io/styles/，Inspiration）同属 Stringers（中文品牌「什么值得做」），但是另一个产品页，不要合并，也不要改动 Stringers Styles 条目。数量口径：2026-12-21 页面与对应 GitHub 仓库 data/catalog.json 均为实测 978、可用 945、值得装 235、同题对比 935、公开排除 33（235+710+33=978），这是当天计数，不要写成永久数字；页面 JSON-LD 仍写 807+，/skills/reports/index.json 与 llms.txt 标 2026-12-11、共 743 条，是旧快照，不要沿用。页面上「实测后排除的」小节标题数字与 33 不一致，以 catalog.json 的 33 为准。对应仓库 https://github.com/komako-workshop/awesome-tested-design-skills，README 由脚本从线上目录每日生成，另附只做推荐、不安装 Skill 的 find-design-skills（npx skills add komako-workshop/awesome-tested-design-skills）；页面安装条复制的却是 Stringers 全流程工具箱的安装提示「请帮我运行 npx skills add komako-workshop/stringers 安装 Stringers」，Stringers Skill 还含 UI 风格、动效、付费墙、ASO、市场数据等模块，本条只收设计 Skill 库，不要把其他模块或内置 Skill 拆开单列。许可：页面 JSON-LD 把数据集标为 MIT 且免费访问，awesome-tested-design-skills 仓库 MIT（列表、生成脚本与内置 Skill）；库内各 Skill 保留各自许可，商用前需查上游仓库。Stringers Styles 条目记录过 stringers.io 的文章、拆解与数据集归 Stringers 所有、引用需署名，措辞与 JSON-LD 的 MIT 不完全一致，不要把整站内容写成 MIT。不要和 Visual Skills（https://visualskills.dev/）、UI Skills（https://www.ui-skills.com/）合并。

- [Stringers Styles](https://stringers.io/styles/) — A gallery of iOS-simulator-rendered mobile app UI styles, each with a DESIGN.md spec (color tokens, typography, radii, spacing, components) and four reference screens, plus one-click prompts and an installable Stringers skill for Claude Code, Cursor, and Codex.
  > 推荐理由：301 套移动端 App UI 风格按极简现代、杂志排版、暗黑仪表、趣味插画、复古拟物、大胆撞色分组，每套附 DESIGN.md 与 4 张参考界面，点「复制给 AI」即可让 Claude Code / Cursor / Codex 照着这套风格设计或重做 SwiftUI / React Native / Flutter 界面，也可多选让 AI 出图对比。适合给移动 App 找界面风格、去掉「AI 味」。按 Inspiration 收风格库站点本身，与 DesignPrompts 的先例一致；不放 Skills（只收可粘贴提示词），也不把单套风格拆开单列。
  > Pricing: 风格库浏览、「复制给 AI」与 Stringers Skill 免费，免登录；仓库代码 MIT 开源
  > 注意：产品名是 Stringers，中文品牌「什么值得做」；风格页 title 是「301 套精选移动端 App UI 设计风格（DESIGN.md），一键给 Claude Code / Cursor 照着做 · 什么值得做」，英文页 title 是 301 Curated iOS UI Design Styles (DESIGN.md) for SwiftUI, Claude Code & Cursor · Stringers。规范 URL 用 https://stringers.io/styles/（canonical 为该地址，带尾斜线）；https://stringers.io/styles 不带斜线也能打开，英文版在 https://stringers.io/en/styles/。推荐帖 https://x.com/stringers_cn/status/2126991025344585747（2026-11-29）写「204 套」，帖内链接带 utm_source / utm_campaign，不要带参数；2026-12-11 线上中英文页、页面内 301 个 ?s= 风格链接与 /styles/index.tsv（301 行数据）均为 301 套，分类合计 66+46+88+44+17+40=301，这是当天计数，不要写成永久数字，也不要沿用帖子的 204。页头安装条复制的安装提示是「请帮我运行 npx skills add komako-workshop/stringers 安装 Stringers」；源仓库 https://github.com/komako-workshop/stringers，Claude Code 插件名为 stringer。该 Skill 是独立开发全流程工具箱，除 UI 风格外还含 60fps 动效、引导与付费墙、推广视频、ASO、过审预检与市场数据 MCP；本条只收 UI 风格库，不要把其他模块拆开单列。市场数据 MCP 的完整 20 个工具需在 stringers.io 免费登录（Google 或手机号），与风格库免登录无关。许可：仓库 README 写明仓库代码 MIT，stringers.io 上的文章、拆解与数据集归 Stringers 所有、引用需署名并附链接；风格库 DESIGN.md 托管在站点 /styles/cards/，不要把整站内容写成 MIT。不要和 Mobbin、Curated、DesignPrompts 合并，也不要和仓库 design-md/ 下的 300 个品牌 DESIGN.md（stringers.io/brands/）混淆。

- [The Component Gallery](https://component.gallery/) — A reference repository of interface components drawn from real-world design systems, comparing how different systems name, design, and document each component.
  > 推荐理由：把各家设计系统里的同一类组件（Accordion、Tabs、Pagination 等）放在一起对照，附定义、别名、截图和指向原系统的链接，适合给组件命名、设计新组件或搭建自己的 design system 时查参考。它本身不提供可安装的组件代码，按 Inspiration 收参考图库本身，不要放 Components 或 Learn。
  > Pricing: 免费
  > 注意：官方名是 The Component Gallery（条目名可简称 Component Gallery，以站点为准）；meta description 写 An up-to-date repository of interface components based on examples from the world of design systems, designed to be a reference for anyone building user interfaces. 规范 URL 用 https://component.gallery/（canonical 与 og:url 均为该地址，带尾斜线）；https://www.component.gallery/ 会 301 到 apex。项目作者 Iain Bean，用 Astro 构建、数据来自 Airtable、托管在 Cloudflare Pages。首页 2026-12-08 写 60 components, 95 design systems, 2,671 examples，这是当天官方计数，不要写成永久数字。About 页明确说 unlike a component library, most of these components aren't ready to use off-the-shelf，因此不要收到 Components。按 Inspiration 收横向对照图库；与 Awesome Design Systems（Learn）互补：那个按系统列表，本站按组件类型对照；About 页也把 Awesome Design Systems 列为相关资源。不要把站内列出的各设计系统拆开单列，也不要和 Learn 的 UI Style Guides 合并。已收录的 UI Design Brain（Create）注明组件数据来源是 component.gallery，二者是不同条目，不要合并。未见定价页或付费墙。

- [Topinspo](https://topinspo.design) — Design inspiration gallery curated by Ian, with a short tools list, GitHub skills for AI agents, and 105 visual design terms with interactive before/after examples you can turn into prompts.
  > 推荐理由：Ian 策展的设计灵感画廊，并配有 Design Vocabulary：官方写明 105 条视觉设计术语，带交互式 Before/After，以及可直接给 AI 的 prompt，能把「说不清哪里不对」转成可执行指令，和只做作品集陈列的灵感站互补。
  > Pricing: 免费浏览
  > 注意：收录首页 https://topinspo.design，不要用带 ?feel=new 的分页。词汇页规范 URL 是 https://topinspo.design/vocabulary；?feel=new 只按最新 addedAt 日期筛选词条（源码中 2026-12-02 为 5 条）。Design Components / Design Prompts 导航标注 Coming soon。站点无定价页或许可证页；侧栏推广的 Design Engineer Notes 课程在 denotes.dev，不是本站定价。源码中画廊 latest 为 562 条，工具清单 80 个，Skills 88 个（starsCheckedAt: 2026-11-18）；这些是前端数据计数，站点未在对外文案中公布画廊或工具总数。作者在站内自称产品设计师 Ian（ianneo.xyz），并展示 Dribbble 10k+ followers、GitHub 10k+ stars、Twitter 10k+ followers。robots.txt Content-Signal: search=yes, ai-train=no, use=reference。

- [UI Skills](https://www.ui-skills.com/) — A curated catalog of design-engineering agent skills — with CLI and MCP — spanning UI polish, accessibility, motion, and frontend craft.
  > 推荐理由：面向设计工程的 Agent Skills 目录站，可浏览并经 CLI / MCP 接到 agent；适合挑技能、对照主题，而不是某一条提示词。按 Inspiration 收目录本身，不要拆 registry 里的技能，也不要收到 Skills。
  > Pricing: 免费浏览与连接；未见独立付费墙
  > 注意：官方名是 UI Skills；规范 URL 用 https://www.ui-skills.com/（https://ui-skills.com/ 会 301 到 www）。2026-12-08 的 /skills/registry.json 列出约 864 条技能（含 baseline-ui、fixing-accessibility、frontend-design、impeccable 等第三方条目），这是当天目录计数，不要写成永久数字，也不要把「约 15 个自有 skill」写成产品口径。站内另有 CLI 与 MCP 入口；本条收目录站，不要和 Visual Skills（https://visualskills.dev/）合并，也不要把 Impeccable 等已单独收录的产品再拆进 Skills。

- [Visual Skills](https://visualskills.dev/) — A directory of visual GitHub agent skills — covering UI, video, illustration, 3D, presentations, and more — with collected demo videos and stills so you can preview the results.
  > 推荐理由：这是一个视觉向 Skills 的目录站，按 GitHub 仓库收录 3D、视频、生图、图表、PPT、动画和设计等方向的技能，并配有预览图和演示视频，适合找灵感或给 Agent 挑技能时对照效果。它不是某一条提示词，也不是作者的个人主页，按 Inspiration 里的灵感目录来收，链到首页。
  > Pricing: 免费浏览
  > 注意：官方名是 Visual Skills；站点 title 是 Visual Skills — Discover visual creation skills。规范 URL 用 https://visualskills.dev/（canonical 与 og:url 均带尾斜杠）。https://www.visualskills.dev 无法正常打开。https://t.co/9oZpYJ46yP 会跳到首页。作者是 sida（@s1dashu），介绍帖为 https://x.com/s1dashu/status/2118380818926055877，发布于 2026-11-06 01:31（Asia/Tokyo）。作者还做了 Quiet.md 和 IP as Logo（https://ipaslogo.com，站内另有 /ip-as-logo 免费吉祥物 logo 页，目录里也有 s1dashu/ip-as-logo-skill），不要和本条合并。官网没有对外写死总数。2026-12-05 的 sitemap 有 200 个 /projects/{id} 详情页，/api/catalog 也是 200 条、200 个不重复仓库，这是当时已发布的目录计数，不要把作者说的「超过 500 Star」写成 500 个技能，也不要把内部调研口径 378 写成当前上架总数。前端翻到末尾的文案是「已经到底了 · 共 N 个项目」。站内已上架分类 12 个：网页 / UI、视频创作、PPT / 演示、动画 / 动效、图解 / 信息图、图像 / 插画、视觉报告、平面 / 品牌、3D / 空间、游戏视觉、数据可视化、CAD / 工程图（另有未上架的 comprehensive / 综合视觉）。内部 scope 写明 378 single visual-goal projects、repository star snapshot >=500、documentation classification, not execution verified。Star 是快照（界面也写 GitHub Star 快照）。当天目录里 199 条 ≥500，仅作者自己的 s1dashu/moe-ui-skill 为 97。release 标签：191 条 2026-10-29-v5-projects378，8 条 2026-11-01-x-new-skills-merge，1 条 2026-11-01-featured-projects。不是每个条目都有 demo：当天 49 条没有配图，38 条是项目名称占位封面，46 条带视频类媒体，不要把「每个 Skills 都有视频或图片效果」写成当前事实。浏览、筛选和预览免费，未见定价页或付费墙。登录（Google）用于收藏和评论；/account、/saved 存在；robots 禁止抓取 /admin、/account、/saved、/api/。有 /privacy 和 /terms（页脚写作使用说明）。支持中、英、日、韩、西。没有 /about 或 /submit 页。不要把目录里的仓库拆成 collection，或逐条收进 Skills。也不要和 tears710/visual-skills-atlas、axtonliu/axton-obsidian-visual-skills 混淆。

## Portfolios

- [Aragakey](https://wxad.design/abc/) — Personal design blog 设计垂点 by Aragakey, a Design Engineer at Tencent's WeChat Ads team, with essays and interactive demos on UI motion, design systems, and making interfaces with AI.
  > 推荐理由：这是 Aragakey 的设计博客「设计垂点」，不是设计工具，也不是系统化教学品牌。作者在个人介绍页写作 Design Engineer @ Tencent，并说明在微信广告团队做 design engineer（UX engineer）。按 Portfolios 里的个人站点来收，链到这篇博客本身，不要链到微信广告设计团队首页，也不要把文章拆开单列。
  > Pricing: 免费浏览
  > 注意：官方站点 title 是「设计垂点」；meta description 以 abc 开头，并写有「过设计点 A，作业务目标 BC 的思考辅助垂线。它们的交点即设计垂点。」规范 URL 用 https://wxad.design/abc/（无尾斜线会 301 到带尾斜线的地址）。https://www.wxad.design 在 2026-12-07 出现 TLS 失败，不要用 www。http://wxad.design/abc/ 同日返回 500，只用 https。https://wxad.design/ 是微信广告设计团队站点（title「微信广告设计」），下面还挂着许多内部工具和实验，不要和本条合并，也不要改收团队首页。作者公开署名是 Aragakey.，有时写作 Aragakey.@wxad.design；个人介绍页是 https://jiangyijie27.github.io/aragakey/（title「hi, i'm aragakey.」），不要把介绍页改成本条主链接，也不要从 GitHub 用户名 jiangyijie27 猜测中文名。CodePen 是 https://codepen.io/aragakey。2026-12-07 首页列出 30 篇可点开的文章，另有 crafts 入口未计入这篇数；这是当天首页计数，不要写成永久数字。免费浏览，未见定价页或付费墙。

- [Yi Xiang](https://xiangyidesign.com/) — Personal portfolio of product designer Yi Xiang, with selected work from TikTok.com and Google Search AI Mode, plus a gallery of creative-coding experiments.
  > 推荐理由：这是 Yi Xiang 的个人作品集，不是设计工具，也不是系统化教学品牌。首页是设计师作品与履历，另有 Vibe Coding 实验画廊，按 Portfolios 里的个人作品集站来收，链到首页。
  > Pricing: 免费浏览
  > 注意：规范 URL 用 https://xiangyidesign.com/（https://www.xiangyidesign.com 的证书与主机名不匹配，无法正常打开）。站点 title 是 Yi's Portfolio；官方名 Yi Xiang 来自首页署名，角色写作 Product Designer，同时写明 Currently at / Sr. UX Designer / Google Search AI Mode。不要从域名猜测中文名。精选作品包含 TikTok.com 等案例，Vibe Coding Gallery 在 /vibe-coding。免费浏览，未见定价页或付费墙。页内社交为 X @yixiang6688、LinkedIn、Instagram @xxiang_yix；Contact 的邮箱是 yix2614@gmail.com。HTML 壳没有 canonical 或 Open Graph 标签，是托管在 Vercel 上的前端应用；2026-12-04 看到的页面 Last-Modified 为 2026-11-25。同作者其他项目或站点不要和本条合并。

- [Zachary Zhang](https://zacharyzhang.com/) — Personal homepage of AI founder Zachary Zhang (張揚), with a resume, a product index, a photography portfolio, and a short blog on AI engineering and interface craft.
  > 推荐理由：这是 Zachary Zhang（页脚写作張揚）的个人主页，不是设计工具，也不是系统化教学品牌。首页是从协议到产品的 Agent / 桌面与组件项目索引，简历写明做产品定义和 UI/UX，博客里有可复制的前端设计规范和动效帖；作品集则是纽约摄影和翻唱，不是 UI 画廊。按 Portfolios 里的个人作品集站来收，链到首页。
  > Pricing: 免费
  > 注意：站点可免费访问，未见定价页或付费墙；页脚版权 © 2026 by Zachary Zhang。站内无“最后更新”字段，博客最新一篇标注 2026-12-01。官方英文名 Zachary Zhang，中文名張揚来自页脚 “BUILT REAL 張揚 MADE INTENTIONAL”，不要从域名猜测。自称 AI founder · Product & technology lead，现居纽约。页脚社交：LinkedIn / X @ZacharyZhang / Instagram / GitHub Raiden-MeixElysia / 小红书 / YouTube；邮箱 yang@zacharyzhang.com。作者给出的项目数字仅作背景、不是本站指标：Ely GPUI 1,272 个组件、43 章画廊、MIT；Mujica UI 100 个组件、MIT；8bit UI 500 个像素风组件、22 个类别；OmarchyCN 自称上线两天近一万次系统下载。博客目前列出 5 篇。本身不是 UI/UX 工具；若要收可落地组件库，应另开 Ely GPUI / Mujica UI / 8bit UI，不要和本条做成 collection。

## Learn

- [Awesome Design Systems](https://github.com/alexpate/awesome-design-systems) — A curated awesome-list of company and product design systems, tagged for components, voice & tone, designer kits, and public source.
  > 推荐理由：把各家设计系统收成一张可查的表，按 Components / Voice & Tone / Designers Kit / Source code 标注能力，适合对照现成 design system 与找参考实现，而不是某一家的系统本身。按 Learn 收目录，不要把表里的系统拆开单列。
  > Pricing: 免费（Unlicense）
  > 注意：官方名是 Awesome Design Systems；仓库 description 写 A collection of awesome design systems；维护者 alexpate。规范 URL 用 https://github.com/alexpate/awesome-design-systems（短链 https://git.io/design-systems 会 301 到该仓库）。许可 Unlicense。README 用表格列出各系统，并定义 Components、Voice & Tone、Designers Kit、Source code 等标签；2026-12-08 约有 160 行系统条目、GitHub 约 26510 star，这是当天计数，不要写成永久数字。默认分支 master。按 Learn 收列表本身，不要把 Ant Design、Primer 等表内项目拆成 Components 或 Inspiration 条目，也不要和 UI Style Guides 合并。

- [Codrops](https://tympanus.net/codrops/) — A web design and frontend publication, founded in 2009, with tutorials, demos, case studies, and a curated exhibition of standout websites.
  > 推荐理由：2009 年起面向网页设计与前端的教程和实验性交互刊物，既有分步教程和可下载 demo，也有精选站点展览，适合对照高质量手写动效与交互，而不是只看 AI 速成案例。
  > Pricing: 免费浏览；可通过 Patreon 支持
  > 注意：规范 URL 用 https://tympanus.net/codrops/（站点 canonical；不要用 http）。About 页自称 publication，创办于 2009 年。栏目包括 Creative Hub、Webzibition、Case Studies、Tutorials、Courses、Creative Spotlights、Studio Stories。官网写明 Webzibition 是精选的 over 2,000 standout websites，不要改成未核对的精确总数。许可页：可下载 demo 默认 MIT（另有说明除外）；design freebies 可用于个人或商用，但不可再分发或转售素材本身；文章允许摘录，不可整篇转载。合作课程是第三方课程（带折扣码），不是 Codrops 自身定价。支持入口：https://www.patreon.com/bePatron?u=2516316 。GitHub：https://github.com/codrops。

- [KurTips (Kurt Wei)](https://kurtwei.com/) — Blender tutorial brand and personal site by Kurt Wei, a former product engineer turned 3D artist and educator.
  > 推荐理由：中国影响力最大的 Blender 教学频道之一，官网沉淀课程品牌与路径，审美与完成度高，适合作为 3D 创作学习入口。
  > Pricing: 免费
  > 注意：主业是教学而非 UI/UX 工具；经维护者批准收录在 learn。X @kurtips。

- [UI Style Guides](https://aresluna.org/ui-style-guides/) — A curated archive of historic UI style guides and interface guidelines, from the early 1980s to today, with PDFs and cleaned-up website mirrors.
  > 推荐理由：把从 1980 年代初至今的界面规范收成一座可查的档案馆，截至 2026-11-26 已有 86 份 style guide；按主题和年代分组，附 PDF、Internet Archive 阅读器和作者整理过的网站镜像，还可打包下载。设计师 Marcin Wichary（Aresluna）整理，适合查原始 HIG、对照各时代设计语言，而不是只看二手截图。
  > Pricing: 免费
  > 注意：正文与策展未使用生成式 AI；仅在格式转换和破解专有格式以恢复文档时用到了一些 AI 技术。发布于 2026-11-25，页面标注更新于 2026-11-26。打包下载：https://aresluna.org/ui-style-guides/ui-style-guides.zip（压缩包还含页面未列出的少量杂项）。

- [Vibe Design Tips](https://vibedesign.tips/) — A series of interface-craft tips with live demos and prompts you can paste into AI coding tools, plus installable Design Skills.
  > 推荐理由：面向 vibe coding 产品的界面细节教程站，每期讲一个交互或视觉细节，带可交互演示和可粘贴提示词，还有成套 Design Skills，适合系统学习如何把 AI 做出来的界面打磨得更有质感。
  > Pricing: 免费浏览；登录后可收藏、划线和下载 Skills
  > 注意：规范 URL 用 https://vibedesign.tips/。官方品牌名是 Vibe Design Tips，页脚版权 © 2026 Kubai，X @kubai087。官网口径是 999 small design tips 系列；2026-12-04 首页进度条写明 28 of 999，这是当时已发布期数，不要把 999 写成已完成总数。浏览免费，无需登录；登录（Google / GitHub / X）只为收藏、划线和下载 Skills。Skills 合集与各期技能在 https://vibedesign.tips/skills/，仓库 https://github.com/kubai087/vibedesign-skills。另有中文等语言版本（如 /zh/）。Kubai Icons、Glasswork、Pro Threads 是同一作者的其他项目，不要和本条合并。

- [大师的AI小灶](https://dsxzai.com/) — A desktop-OS-styled personal site for an AI how-to brand aimed at working professionals, with tutorials, interactive cases, and links out to the team's social channels.
  > 推荐理由：这是一个做成「小灶 OS」桌面/手机系统界面的个人站，品牌定位是面向职场人群的 AI 实战内容品牌，技巧教程、上线案例和各平台入口都放在这个界面里，适合当实战教学入口来查，而不是一个可安装的 UI 组件库。
  > Pricing: 免费
  > 注意：站点自称面向职场人群的 AI 实战内容品牌；本身不是 UI/UX 工具。终端公开数据：全网粉丝 50,000+，精选实战教程 10+，同步更新平台 5 个。Safari「上线效果」列出 23 个案例标题，说明是从本地 Claude Fable / Claude Design 工程提取。团队名片为大师、红豆、Jadon7。桌面版 https://dsxzai.com/小灶 OS · 电脑版.html，手机会跳到手机版。

## Skills

- [AI 产品设计走查](https://x.com/vista8/status/2119574943021371755) — A prompt that has an agent audit every page and interaction across information architecture, user flow, efficiency, feedback, visual hierarchy, and component consistency.
  > 推荐理由：让 Agent 按产品经理、UX 研究员和 UI 设计师的视角主动走查每个页面与交互，从六个维度判断问题优先级并给出可执行方案，适合打磨产品而不是只做到能用。
  > 注意：来源是向阳乔木（@vista8）在 2026-11-09 07:37（Asia/Shanghai）发布的帖子。规范 URL 用 https://x.com/vista8/status/2119574943021371755，不要带追踪参数。只收录原帖引号内的提示词正文；引号后的 “AI 会挨个功能截图，查看优化 UI 细节…” 是作者说明，不写入 prompt。原文写作「高优先级交子 Agent 修复」，收录时保留原文，疑为「交予」。原帖另附 4 张走查截图。不要和「视频动作拆解复刻」合并。

  ```
  你是产品经理、UX 研究员与顶级 UI 设计师的集合体，现在主动走查产品每一个页面与交互细节，无需等待指令，自行决定顺序与优先级。

  从信息架构、用户流程、操作效率、反馈机制、视觉层级、组件一致性六个维度同步审视，发现问题立即判断严重程度，高优先级交子 Agent 修复，其余整理成可执行方案。

  以真实用户的认知负担与情绪体验为最终标准，目标是达到行业顶级，不是"能用就行"。
  ```

- [anti-slop](https://github.com/Gesso-Build/skills/tree/main/skills/anti-slop) — An agent skill that runs 73 deterministic slop guards on HTML and CSS to catch tells that make UI read as AI-generated, auto-fixes safe cases, and reports the rest with concrete edits.
  > 推荐理由：对 HTML/CSS 运行 73 条固定的「slop guard」规则，找出渐变裁切标题、默认靛蓝、emoji 图标等常见 AI 生成痕迹，能安全改写的自动修复，其余给出具体修改建议，也可接入 CI，适合不靠主观判断地检查界面。
  > Pricing: MIT 开源免费
  > 注意：官方 Skill 名是 anti-slop，来源仓库 https://github.com/Gesso-Build/skills，作者 Gesso Build。规范 URL 用技能目录 https://github.com/Gesso-Build/skills/tree/main/skills/anti-slop。许可：MIT。安装命令为 npx -y @gessobuild/anti-slop install，也可用 npx skills add Gesso-Build/skills，或作为 Claude Code 插件安装。按维护者意见，本条 prompt 只写简短用法，并附上游技能目录链接；完整 SKILL.md 及技能附带的参考文件见该链接。技能引用同目录的 references/rules.md（规则详情，约 65 KB），完整内容在上游技能目录；检测本身由 npm 包 @gessobuild/anti-slop 的确定性引擎执行，只复制 SKILL.md 不能运行检查。这是该仓库唯一的 Skill。miqdadbadjuber/anti-slop（antislop-ui 等）是另一个同名项目，不要混淆。来源是 Ian（@ianneo_ai）整理的 Topinspo Skills 页 Review 分类 https://www.topinspo.design/skills?category=Review；按维护者意见先收进 Skills，之后会重新整理分类。2026-12-23 GitHub 显示该仓库约 98 star，这是当天计数，不要写成永久数字。

  ```
  Use the anti-slop skill to check the target HTML/CSS screen for tells that make UI read as AI-generated.
  Read the full SKILL.md and its bundled references/rules.md first, then follow their rules:
  https://github.com/Gesso-Build/skills/tree/main/skills/anti-slop
  Apply the 73 slop guards, auto-fix only cases that are safe to rewrite, and report every remaining issue with a concrete edit.
  ```

- [audit-ai-design-slop](https://github.com/MengTo/Skills/tree/main/agent-skills/ui/audit-ai-design-slop) — An agent skill that audits websites, apps, screenshots, mockups, and design code for harmful AI-design clichés, generic generated defaults, and established UI defects.
  > 推荐理由：审查网站、应用、截图、设计稿或界面代码中的 AI 设计套路、通用生成默认样式和已知 UI 缺陷，给出有依据、以删减为主的清理方案，不擅自重新设计，适合排查「看着像 AI 生成」的界面。
  > Pricing: MIT 开源免费
  > 注意：官方 Skill 名是 audit-ai-design-slop，来源仓库 https://github.com/MengTo/Skills，作者 Meng To。规范 URL 用技能目录 https://github.com/MengTo/Skills/tree/main/agent-skills/ui/audit-ai-design-slop。许可：MIT。UI Skills 页面给出的安装命令为 npx skills add https://github.com/MengTo/Skills --skill audit-ai-design-slop；仓库 README 写的是把对应 SKILL.md 交给 Codex、Claude Code 或 Cursor 使用。按维护者意见，本条 prompt 只写简短用法，并附上游技能目录链接；完整 SKILL.md 及技能附带的参考文件见该链接。整页或整站审查时要求读取同仓库相邻目录的 ../no-ai-design-slop/ARTICLE.md；同目录另有 REFERENCES.md 和 agents/openai.yaml。这些文件都在上游仓库对应目录。同仓库收录约 310 个 SKILL.md，本条只收 audit-ai-design-slop，不要和同仓库的 no-ai-design-slop 混淆。Gesso-Build/skills 的 anti-slop 是另一个同主题 Skill。来源是 Ian（@ianneo_ai）整理的 Topinspo Skills 页 Review 分类 https://www.topinspo.design/skills?category=Review；按维护者意见先收进 Skills，之后会重新整理分类。2026-12-23 GitHub 显示该仓库约 13,444 star，这是当天计数，不要写成永久数字。

  ```
  Use the audit-ai-design-slop skill to audit the target website, app, screenshot, mockup, or design code for AI-design clichés, generic defaults, and established UI defects.
  Read the full SKILL.md and the reference files it points to first, and follow them:
  https://github.com/MengTo/Skills/tree/main/agent-skills/ui/audit-ai-design-slop
  Report evidence-based findings and a cleanup plan that favors removal, without redesigning the product.
  ```

- [break-ui](https://github.com/emilkowalski/skills/tree/main/skills/break-ui) — An agent skill that stress-tests a component or screen with worst-case data, such as long names, empty lists, emoji, and non-Latin text, then reports what broke and how to fix it.
  > 推荐理由：专门用超长名字、空列表、缺失字段、emoji、非拉丁文字等极端数据去压测组件或页面，把结果放在「Worst case」开关后面渲染，再逐条报告哪里坏了、怎么修，适合交付前排查只在真实数据下才暴露的布局和溢出问题。
  > Pricing: MIT 开源免费
  > 注意：官方 Skill 名是 break-ui，来源仓库 https://github.com/emilkowalski/skills，作者 Emil Kowalski。规范 URL 用技能目录 https://github.com/emilkowalski/skills/tree/main/skills/break-ui。许可：MIT。安装命令为 npx skills@latest add emilkowalski/skills，也可作为 Claude Code 插件安装（/plugin marketplace add emilkowalski/skills）。按维护者意见，本条 prompt 只写简短用法，并附上游技能目录链接；完整 SKILL.md 及技能附带的参考文件见该链接。技能运行时要求先读取同目录的 CATALOG.md（极端数据取值目录，约 8.3 KB），该文件在上游技能目录。SKILL.md 里出现的邮箱（如 acme.com、example.com）是极端数据示例，不是作者联系方式。同仓库另有 emil-design-eng 等 22 个 Skill，本条只收 break-ui。来源是 Ian（@ianneo_ai）整理的 Topinspo Skills 页 Review 分类 https://www.topinspo.design/skills?category=Review；按维护者意见先收进 Skills，之后会重新整理分类。2026-12-23 GitHub 显示该仓库约 67,558 star，这是当天计数，不要写成永久数字。

  ```
  Use the break-ui skill to stress-test the target component or screen with worst-case data such as very long names, empty lists, missing fields, emoji, and non-Latin text.
  Read the full SKILL.md and its bundled CATALOG.md of extreme values first, and follow them:
  https://github.com/emilkowalski/skills/tree/main/skills/break-ui
  Render the worst-case states, then report what broke, why, and how to fix it.
  ```

- [design-everyday-things](https://github.com/wondelai/skills/tree/main/design-everyday-things) — An agent skill that applies foundational design principles from The Design of Everyday Things, such as affordances, signifiers, constraints, feedback, and conceptual models, to explain confusing interfaces.
  > 推荐理由：用《设计心理学》（The Design of Everyday Things）里的可供性、意符、约束、反馈和心智模型，以及执行与评估的鸿沟，分析界面为什么让人不知道怎么用，适合排查可发现性和易理解性问题。
  > Pricing: MIT 开源免费
  > 注意：官方 Skill 名是 design-everyday-things，来源仓库 https://github.com/wondelai/skills，作者 wondelai。规范 URL 用技能目录 https://github.com/wondelai/skills/tree/main/design-everyday-things。许可：MIT。安装命令为 npx skills add wondelai/skills/design-everyday-things --global，也可通过 Claude Code 插件 ux-design@wondelai-skills 安装。按维护者意见，本条 prompt 只写简短用法，并附上游技能目录链接；完整 SKILL.md 及技能附带的参考文件见该链接。技能在各原则下会引用同目录 references/ 下的 10 个文件，这些文件都在上游技能目录。与 refactoring-ui、ux-heuristics 同属 wondelai/skills，三条分开收录。来源是 Ian（@ianneo_ai）整理的 Topinspo Skills 页 Review 分类 https://www.topinspo.design/skills?category=Review；按维护者意见先收进 Skills，之后会重新整理分类。2026-12-23 GitHub 显示该仓库约 3,765 star，这是当天计数，不要写成永久数字。

  ```
  Use the design-everyday-things skill to review the target interface with the principles of The Design of Everyday Things: affordances, signifiers, constraints, feedback, and conceptual models.
  Read the full SKILL.md and its references/ files first, and follow them:
  https://github.com/wondelai/skills/tree/main/design-everyday-things
  Explain where users cannot discover or understand how to act, and suggest concrete fixes.
  ```

- [improve-ui](https://github.com/ibelick/skills/tree/main/skills/improve-ui) — An agent skill that audits an existing product surface against its own design evidence, keeps the product's identity, and writes self-contained implementation plans without modifying product source.
  > 推荐理由：对照产品自身的设计体系审查已有界面，保留原有风格，只读源码不改动，把用户选定的改动写成可交给其他 Agent 执行的独立方案，适合在不推翻原设计的前提下整理修改计划。
  > Pricing: MIT 开源免费
  > 注意：官方 Skill 名是 improve-ui，来源仓库 https://github.com/ibelick/skills，作者 Julien Thibeaut（ibelick）。规范 URL 用技能目录 https://github.com/ibelick/skills/tree/main/skills/improve-ui。许可：MIT。安装命令为 npx skills add ibelick/skills。按维护者意见，本条 prompt 只写简短用法，并附上游技能目录链接；完整 SKILL.md 及技能附带的参考文件见该链接。写方案时要求读取同目录的 references/plan-template.md（方案模板），另有 agents/openai.yaml；这些文件都在上游技能目录。源仓库是 ibelick/skills，不是 ibelick/ui-skills。Topinspo 的 Skills 页把本 Skill 链到 ibelick/ui-skills/tree/main/skills/improve-ui 并显示 11.2k Star，该路径返回 404，11.2k 是 UI Skills 目录站仓库的 Star 数，不要沿用。作者另做的 UI Skills 目录站 https://www.ui-skills.com/ 已作为 Inspiration 条目 UI Skills 收录，不要合并。来源是 Ian（@ianneo_ai）整理的 Topinspo Skills 页 Review 分类 https://www.topinspo.design/skills?category=Review；按维护者意见先收进 Skills，之后会重新整理分类。2026-12-23 GitHub 显示该仓库约 3,772 star，这是当天计数，不要写成永久数字。

  ```
  Use the improve-ui skill to audit the target product surface against its own design evidence, keeping the product's existing identity.
  Read the full SKILL.md and its plan template at references/plan-template.md first, and follow them:
  https://github.com/ibelick/skills/tree/main/skills/improve-ui
  Do not modify product source. Propose improvements, and for the changes I select, write self-contained implementation plans another agent can execute.
  ```

- [interface-review](https://github.com/jakubkrehel/skills/tree/main/skills/interface-review) — An agent skill that reviews a branch, pull request, or uncommitted change for the interface problems it introduced or regressed, across accessibility, layout, writing, typography, color, UI, and motion.
  > 推荐理由：只审查当前分支、PR 或未提交改动引入或导致退化的界面问题，覆盖无障碍、布局、文案、排版、颜色、UI 与动效，并要求不改动工作区，适合合并代码前做界面回归检查。
  > Pricing: MIT 开源免费
  > 注意：官方 Skill 名是 interface-review，来源仓库 https://github.com/jakubkrehel/skills，作者 Jakub Krehel。规范 URL 用技能目录 https://github.com/jakubkrehel/skills/tree/main/skills/interface-review。许可：MIT。安装命令为 npx skills add jakubkrehel/skills。按维护者意见，本条 prompt 只写简短用法，并附上游技能目录链接；完整 SKILL.md 及技能附带的参考文件见该链接。技能会引用同目录的 scope-resolution.md（审查目标的解析规则）和 removed-signals.md（判断被删除代码是否构成退化），另有 agents/openai.yaml；这些文件都在上游技能目录。frontmatter 写了 disable-model-invocation: true，即设计为由用户显式调用，不会被模型自动触发。同仓库另有 better-ui 等 16 个 Skill，本条只收 interface-review。来源是 Ian（@ianneo_ai）整理的 Topinspo Skills 页 Review 分类 https://www.topinspo.design/skills?category=Review；按维护者意见先收进 Skills，之后会重新整理分类。2026-12-23 GitHub 显示该仓库约 14,536 star，这是当天计数，不要写成永久数字。

  ```
  Use the interface-review skill to review the current branch, PR, or uncommitted work for interface problems they introduced or regressed, across accessibility, layout, writing, typography, color, and motion.
  Read the full SKILL.md and its scope-resolution.md and removed-signals.md first, and follow them:
  https://github.com/jakubkrehel/skills/tree/main/skills/interface-review
  Do not edit the working tree; report findings with locations and fixes.
  ```

- [IP as Logo](https://github.com/s1dashu/ip-as-logo-skill) — An agent skill for generating extremely simple, cute, rounded IP mascot character images with a dominant lower-left composition and a solid background color.
  > 推荐理由：这是一条可安装的设计类 Agent Skill，用来生成极简、圆润、略带新拟物感的 IP 吉祥物图，适合交给兼容的 Agent 按工作流出图，而不是一个灵感目录或独立设计工具。按 Skills 收，不要和 Visual Skills 目录合并，也不要改收成 https://ipaslogo.com。
  > Pricing: MIT，免费
  > 注意：官方名是 IP as Logo，Agent Skills 里的 name 是 ip-as-logo。规范 URL 用源仓库 https://github.com/s1dashu/ip-as-logo-skill。作者是 sida（@s1dashu），与 Visual Skills 是同一作者，不要和那条 Inspiration 目录合并。仓库 README 还指向免费技能站 https://visualskills.dev/ip-as-logo（可搜索、可下载现成 logo，并写明可商用），以及安装命令 npx skills@latest add s1dashu/ip-as-logo-skill。不要把 https://ipaslogo.com 或站内 /ip-as-logo 页改成本条主链接。许可是 MIT（Copyright (c) 2026 s1dashu）。技能本身是一份 SKILL.md 指令文档，本条 prompt 收录该文件全文（含 YAML frontmatter）。它面向兼容 Agent Skills 格式的 Agent，README 点名 Codex、Coze、Doubao、YouMind、Manus、Gemini Apps、Replit Agent，并要求有顶级图像模型；不要写成绑定某一个产品。README 写明不会回退到 SVG。2026-12-07 GitHub 显示约 6834 star，这是当天计数，不要写成永久数字。仓库创建于 2026-08-18，当时最近一次推送是 2026-11-06。

  ````
  ---
  name: ip-as-logo
  description: Generate extremely simple, cute, personified square character images with rounded heavy forms, two purposeful character colors, one solid background color, and a dominant lower-left composition. Use when creating an animal, creature, robot, ghost, plant, object, or other character image, including when the agent should infer three product-relevant directions and propose six independent candidates for approval.
  ---

  # IP as Logo

  Create the simplest possible cute IP character: a compact, lovable symbol that remains recognizable at `32 × 32`, not a detailed character illustration.

  ## Workflow

  1. Parse the request for an explicit IP subject and available product context. Do not ask the user to choose a color mode unless they explicitly want to control it.
  2. When the user has not specified an IP subject and the current workspace is a product repository, inspect relevant read-only context before asking questions. Prefer the README, product docs, package or app metadata, landing-page copy, manifests, and design tokens. Treat context as sufficient when the product purpose, primary audience, and intended personality can be inferred with reasonable confidence.
  3. When product context is insufficient, ask one consolidated round of background questions covering what the product does, who it serves, and how it should feel. Do not start a second background questionnaire. Continue with the best supported interpretation after the answer.
  4. Once context is sufficient, always present three concise directions before generation and explicitly propose generating six independent candidates in one batch. Do not generate until the user agrees, unless the current request already explicitly authorizes six outputs or asks the agent to proceed without another confirmation.
  5. Choose the three proposed directions deliberately:
     - When the user explicitly specifies an IP subject, keep that subject and propose three distinct design treatments based on silhouette treatment, secondary color region, defining feature, or personality emphasis.
     - When the user does not specify an IP subject, propose three genuinely different IP subjects or metaphors. Tie each one to a different product attribute or brand promise; do not return three arbitrary animals with no rationale.
  6. Interpret the user's response exactly:
     - If the user accepts all three directions and the six-image proposal, generate two independent variants per direction and label them `A1`, `A2`, `B1`, `B2`, `C1`, and `C2`. All six candidates emerge from the lower-left; vary silhouette, expression, crop, and colors rather than emergence side.
     - If the user selects one direction but accepts six images, generate six controlled variants of that direction and label them `A1` through `A6`. All six variants emerge from the lower-left.
     - If the user rejects the proposed quantity, directions, or distribution, follow the user's replacement instructions without arguing for the default.
     - For every batch size, all mascots peek in from the left, normally the lower-left corner. Never alternate sides or introduce right-side variants. Only an explicit user request may override this direction; do not use center or bottom-center by default.
  7. Default every candidate to exactly three semantic colors in the complete image: exactly two IP base colors plus exactly one background color. Reuse the two IP colors for facial marks rather than introducing additional semantic colors. Follow an explicit user request for another color count. Keep required product cues, identifying features, complexity limits, and any supplied palette consistent enough for useful comparison.
  8. Before generation, require a top-tier image model: prefer GPT Image 2; also support Seedance 5.0 Pro, Nano Banana Pro (Gemini Image Pro), or Nano Banana 2 (Gemini Image Flash). If none is available, ask the user to enable a suitable tool or provide its API key. Never fall back to SVG generation. Use another available image model only with the user's explicit consent, and warn that its quality may not match the recommended models. Do not fabricate generated results.
  9. If the runtime supports subagents, parallelize the six independent candidates up to the available concurrency. Give every subagent the same product brief, shared constraints, and one assigned direction or variant; run remaining candidates in subsequent waves when capacity is limited. If subagents are unavailable, generate the candidates through separate image-generation calls or jobs.
  10. If the user supplies a background palette, reserve every supplied color for backgrounds unless they explicitly say otherwise. Choose exactly two IP base colors independently for the subject and context unless the user also assigns subject colors. Do not treat any historical or example palette as a closed list of allowed backgrounds.
  11. Abstract each subject using the complexity budget below. Generate every candidate as a separate full-resolution square asset; never ask an image model to compose a contact sheet, grid, or multi-image sheet. Do not use previous candidates as image references when testing prompt-only reproducibility.
  12. Treat each batch as a one-pass creative draw. Generate every requested candidate once, then preserve and deliver every returned result as-is. Do not inspect outputs to block delivery, classify them as recommended or non-recommended, retry them automatically, or repair them with post-processing.
  13. Preserve and label every generated result. Report every label, IP direction and rationale, assigned corner, saved path, prompt/color mapping, and dimensions. Present all results together; generate refinements or replacements only when the user explicitly asks for another draw.

  When proposing directions before generation, describe each in one compact line: `<IP subject> — <product connection> — <defining silhouette>`. End with a direct proposal to generate six images using the distribution above. Do not turn the discovery phase into a long branding workshop unless the user asks for one.

  ## Complexity budget

  - Build one dominant continuous outer silhouette from roughly `4–7` large basic geometric shapes. Merge or delete any shape that does not carry identity, expression, or recognition.
  - Use at most one species-defining feature: for example, one large pouch beak, one pair of curled horns, or one broad visor.
  - Use at most two broad internal color regions corresponding to the two IP base colors. Keep the face to two eyes and, only when needed for the expression, one tiny mouth. Omit eyebrows, highlights, nostrils, texture, outlines, and decorative marks unless essential for recognition.
  - Remove repeated feathers, scales, fur tufts, armor plates, buttons, screws, numbers, labels, and other illustrative detail.
  - Make simplification, cuteness, and an endearing baby-like personality the decisive qualities. Favor a large head, compact proportions, soft cheeks, widely spaced simple eyes, and a calm friendly expression when appropriate to the subject.
  - Require a readable black silhouette and recognizability at `32 × 32`. If a feature disappears or becomes noise at that size, enlarge, merge, or remove it.

  ## Shape language and composition

  - Use thick, rounded, weighty contours and broad color masses.
  - Forbid sharp corners, pointed ears or beaks, needle-like tails, thin antennae, thin smiles, narrow gaps, and acute flame or feather tips. Replace every necessary tip with a visibly blunt rounded end.
  - Show both members of paired identifying features, such as ears, horns, wings, gills, or bells.
  - Show the character upright and emerging from the lower-left corner, filling about `85–95%` of the canvas so the IP remains visually dominant.
  - Cropping at the bottom or left side is welcome when it strengthens the sense of emerging from that corner, but do not prescribe exact edge contact or a fixed crop.
  - Never center or bottom-center the character unless the user explicitly requests it.
  - Preserve both members of paired identifying features within the visible composition.
  - Keep the artwork upright; never rotate the canvas or tilt the main mark without an explicit request.

  ## Simplicity and visual treatment

  - Start from large, clean semantic shapes and the strongest possible simple silhouette. The character should be understood immediately, before any internal feature is noticed.
  - Prefer fewer, larger, softer forms over extra definition. Do not add a feature merely to explain anatomy or material.
  - Keep facial marks tiny, simple, and subordinate. Do not add glossy hotspots or detailed cavity rendering to eyes, mouths, noses, or other small features.
  - Keep the named background color visually solid and uniform, without scenery, texture, halo, vignette, or lighting variation.
  - Ask for the subtle dimensional effect only with the single sentence used in the Prompt skeleton. Do not expand it into numerical strength or instructions for gradients, highlights, or shadows. Incidental gradients, shading, or mild dimensionality returned by the generator are acceptable and must not trigger filtering or retrying.
  - Keep the requested visual direction graphic and simple rather than asking for clay, inflatable, plastic, plush, toy-like, or photorealistic rendering.

  ## Color and canvas

  - Default to exactly three semantic colors in the complete image: exactly two IP base colors plus exactly one background color.
  - Choose the two IP colors from the product context, subject identity, intended personality, and user request. Organize both into broad purposeful masses; reuse one for facial marks and keep the other in one continuous defining region rather than scattering decorative fragments.
  - Choose both subject colors independently from the background. Favor clear, lively subject colors when appropriate, but do not impose global saturation, OKLCH, hue-shift, or chroma bands on the IP.
  - Choose the background freely for the context or from a user-supplied palette. Unless the user asks for vivid color, gently mute the background by lowering its saturation a little; keep it clearly chromatic and intentional rather than vivid, gray, or muddy. Historical palettes and examples are suggestions only, never an allowlist or mandatory default palette.
  - Preserve clear visual separation between the dominant IP silhouette, its facial marks, and the background. If a user-supplied background causes weak separation, adjust the subject colors first rather than replacing the requested background.
  - Across a batch, vary the two-IP-color strategies deliberately instead of repeating the same neutral-heavy combination.
  - Treat the two character colors as semantic color families. Incidental tonal variation within either family does not invalidate an output.
  - Name the intended solid background color directly. Ask for it to fill every open area and the unoccupied corners while the assigned emergence corner is occupied by the character. Do not use image-mode terms such as `opaque`, `alpha`, or `transparency` in the generation prompt.
  - Generate a direct `1:1` square with square outer corners. Request approximately `1536 × 1536`; accept and preserve a native `1254 × 1254` result when that is the service output limit. Never resample merely to reach the requested number.

  ## Prompt skeleton

  ### Route constraints by generator capability

  Determine the available image model and its actual tool schema from runtime metadata, configured provider documentation, or an explicit user statement. Do not guess a model or invent unsupported parameters.

  Describe the requested visual as an image only. Never tell the image generator that the image is a `logo`, `brand mark`, `app icon`, `icon asset`, or intended for any of those uses. Do not prepend use-case or asset-type scaffolding that reveals such a use. This rule applies only to the generation prompt; the surrounding user conversation and Skill name may still describe the broader project.

  - For modern instruction-following image models such as GPT Image 2, Nano Banana Pro, Nano Banana 2, and Seedance 5.0 Pro, keep the complete positive prompt and express the minimal exclusions as the natural-language `Constraints:` line inside the main prompt. Do not create a separate negative-prompt payload for these models.
  - For an older model or runtime that explicitly exposes a dedicated parameter such as `negative_prompt`, keep every positive prompt line unchanged and deliver the minimal exclusions through that dedicated parameter in the syntax required by the available adapter. Omit the natural-language `Constraints:` line from the main prompt to avoid duplicating the same exclusions in both channels.
  - For an older model without a dedicated negative-prompt parameter, follow its documented prompt format. When only one prompt string is available, retain the concise natural-language `Constraints:` line.
  - Record the model or provider, the detected constraint-delivery mode (`main-prompt constraints` or `dedicated negative parameter`), and the exact constraint text or payload in the generation report.

  When a dedicated legacy negative-prompt parameter is available, adapt this minimal payload to its required syntax:

  ```text
  text, watermark, borders, frames, cards, presentation masks, extra subjects, scenery, thin fragile lines, sharp tips, photorealistic materials, strong three-dimensional rendering, external cast shadows
  ```

  For modern instruction-following models and single-prompt interfaces, use the following complete prompt:

  ```text
  Create one complete full-bleed 1:1 square image.
  Background: fill the entire square with solid <background>. Keep <background> visible in every open area and in the corners not occupied by the character; the assigned emergence corner must be occupied by the character.
  Subject: place one extremely simplified, cute, endearing <subject> IP character on the background, reduced to one soft rounded continuous silhouette and one defining feature.
  Complexity: use only 4–7 large basic shapes and at most two broad internal color regions. Use two simple eyes and add one tiny mouth only when it helps the expression. Remove every nonessential line, outline, anatomical detail, texture, and decoration. Keep the character readable at 32 × 32.
  Color behavior: use exactly three semantic colors in the complete image: exactly two IP base colors plus the background color. Choose the two IP colors from the subject and context, organize both into broad purposeful masses, and reuse them for facial marks. Choose the background independently or follow the user's supplied background. Unless the user asks for vivid color, lower the background saturation slightly so it feels gently muted and restrained while remaining clearly chromatic, clean, and intentional rather than gray or muddy. Keep the IP, facial marks, and background clearly separated. Treat any example palette as optional inspiration, never as an allowlist.
  Composition: keep the character upright and emerging from the lower-left corner, filling about 85–95% of the square so it remains visually dominant. Cropping at the bottom or left side is welcome when it strengthens the corner emergence. Preserve both paired identifying features. Never center or bottom-center the character.
  Style: make simplification, cuteness, and lovable baby-like appeal the strongest qualities. Use large soft forms, compact proportions, thick rounded contours, and an ultra-clean graphic treatment. Prefer one clear shape over several explanatory details. Add an extremely, extremely subtle, almost imperceptible sense of depth through a barely-there neo-skeuomorphic treatment.
  Finish: show only the character on the full-canvas background, with clean surfaces and normal square outer corners.
  Constraints: Use no text or watermark. Add no borders, frames, cards, or presentation masks. Include one character only, with no extra subjects or scenery. Use no fragile lines, sharp tips, unnecessary outlines, tiny details, or decorative marks. Add no photorealistic material, dramatic bevel, glossy hotspot, deep occlusion, extrusion, strong three-dimensional rendering, or external cast shadow. Keep the background solid and uniform, with no texture, vignette, or lighting variation.
  ```

  ## Delivery behavior

  - Treat generation as a stochastic draw, not a conformance test.
  - Generate the requested number of independent candidates once and deliver every returned image.
  - Do not inspect or report alpha, transparency, or background mode by default.
  - Do not block delivery, rank candidates as compliant or non-compliant, mark them as recommended or non-recommended, or automatically retry any result because of its background, colors, detail, composition, gradient, shading, or dimensionality.
  - Do not post-process a result to make it appear more compliant. If the user later requests another direction or replacement, generate a new independent candidate in response to that explicit request.
  ````

- [refactoring-ui](https://github.com/wondelai/skills/tree/main/refactoring-ui) — An agent skill that audits and fixes visual hierarchy, spacing, typography, color, and depth in web UIs, based on the Refactoring UI framework.
  > 推荐理由：按《Refactoring UI》的方法审查并修正网页界面的视觉层级、间距、字体、配色与景深，适合把看着粗糙、业余的页面整理出清晰结构和质感。
  > Pricing: MIT 开源免费
  > 注意：官方 Skill 名是 refactoring-ui，来源仓库 https://github.com/wondelai/skills，作者 wondelai。规范 URL 用技能目录 https://github.com/wondelai/skills/tree/main/refactoring-ui。许可：MIT。安装命令为 npx skills add wondelai/skills/refactoring-ui --global，也可通过 Claude Code 插件 ux-design@wondelai-skills 安装。按维护者意见，本条 prompt 只写简短用法，并附上游技能目录链接；完整 SKILL.md 及技能附带的参考文件见该链接。技能在涉及组件进阶模式、深色主题、无障碍、动效微交互、数据可视化时会引用同目录 references/ 下的 5 个文件，这些文件都在上游技能目录。与 ux-heuristics、design-everyday-things 同属 wondelai/skills，三条分开收录。GitHub 上还有多个同名的 Refactoring UI Skill 仓库（如 s0xDk/refactoring-ui-skill、edisonmbli/refactoring-ui-skill），本条对应 Topinspo Skills 页链接的 wondelai/skills，不要混用。来源是 Ian（@ianneo_ai）整理的 Topinspo Skills 页 Review 分类 https://www.topinspo.design/skills?category=Review；按维护者意见先收进 Skills，之后会重新整理分类。2026-12-23 GitHub 显示该仓库约 3,765 star，这是当天计数，不要写成永久数字。

  ```
  Use the refactoring-ui skill to audit the target web UI with the Refactoring UI framework: visual hierarchy, spacing, typography, color, and depth.
  Read the full SKILL.md and the relevant files in its references/ folder first, and follow them:
  https://github.com/wondelai/skills/tree/main/refactoring-ui
  List what looks weak and why, then give specific fixes for each issue.
  ```

- [ui-review](https://github.com/arla6ka/design.how/tree/main/skills/ui-review) — An agent skill that critiques a screen, flow, prototype, or running build, including accessibility, from captured renders at multiple widths, and ranks what is broken.
  > 推荐理由：以上线前的页面、流程、原型或运行中的构建为对象，按多种宽度截图取证，连同无障碍一起审查，并按严重度排出问题，适合发布前做界面走查。
  > Pricing: MIT 开源免费
  > 注意：官方 Skill 名是 ui-review，来源仓库 https://github.com/arla6ka/design.how，作者 Arlan Marat（design.how）。规范 URL 用技能目录 https://github.com/arla6ka/design.how/tree/main/skills/ui-review。许可：MIT。安装命令为 npx skills@latest add https://design.how 或 npx skills@latest add arla6ka/design.how，会安装整套 Skill。按维护者意见，本条 prompt 只写简短用法，并附上游技能目录链接；完整 SKILL.md 及技能附带的参考文件见该链接。严重度、13 条标准和边界情况写在同目录的 references/criteria.md，截图可借助同仓库 build-design-system 的 capture.mjs；这些文件都在上游仓库。同仓库收录约 85 个 SKILL.md（含设计系统和 vault 视觉效果），本条只收 ui-review。来源是 Ian（@ianneo_ai）整理的 Topinspo Skills 页 Review 分类 https://www.topinspo.design/skills?category=Review；按维护者意见先收进 Skills，之后会重新整理分类。2026-12-23 GitHub 显示该仓库约 722 star，这是当天计数，不要写成永久数字。

  ```
  Use the ui-review skill to critique the target screen, flow, prototype, or running build before it ships, including accessibility.
  Read the full SKILL.md and its references/criteria.md (severity levels, criteria, and edge cases) first, and follow them:
  https://github.com/arla6ka/design.how/tree/main/skills/ui-review
  Base findings on renders captured at multiple widths, and rank what is broken by severity.
  ```

- [userinterface-wiki](https://github.com/raphaelsalaja/userinterface-wiki/tree/main/skills) — An agent skill distilled from userinterface.wiki, with UI/UX best-practice rules for web interfaces covering animation, CSS, audio, typography, UX patterns, prefetching, and icons.
  > 推荐理由：把 userinterface.wiki 的 Web UI 最佳实践整理成 Agent Skill，覆盖动效、CSS、音效、排版、UX 定律、预加载和图标等规则，审查时输出 file:line 形式的问题，适合按细颗粒度清单检查界面实现。
  > Pricing: MIT 开源免费
  > 注意：官方 Skill 名是 userinterface-wiki，来源仓库 https://github.com/raphaelsalaja/userinterface-wiki，作者 Raphael Salaja。规范 URL 用技能目录 https://github.com/raphaelsalaja/userinterface-wiki/tree/main/skills。许可：MIT。安装命令为 npx skills add raphaelsalaja/userinterface-wiki（见 https://www.userinterface.wiki/skill）。按维护者意见，本条 prompt 只写简短用法，并附上游技能目录链接；完整 SKILL.md 及技能附带的参考文件见该链接。技能目录下还有 skills/rules/ 中的逐条规则文件和 skills/AGENTS.md（完整展开版，约 87 KB），SKILL.md 写明完整指南见 AGENTS.md；这些文件都在上游技能目录。官网是 https://www.userinterface.wiki/，本条 url 用 GitHub 上的技能目录。SKILL.md 的 description 写覆盖 11 类，skills/AGENTS.md 摘要写 152 条规则、12 类，口径不一致，条目正文不写具体数量。这是该仓库唯一的 Skill。来源是 Ian（@ianneo_ai）整理的 Topinspo Skills 页 Review 分类 https://www.topinspo.design/skills?category=Review；按维护者意见先收进 Skills，之后会重新整理分类。2026-12-23 GitHub 显示该仓库约 979 star，这是当天计数，不要写成永久数字。

  ```
  Use the userinterface-wiki skill to review the target web interface against the UI/UX best practices from userinterface.wiki, covering animation, CSS, audio, typography, UX patterns, prefetching, and icons.
  Read the full SKILL.md, skills/AGENTS.md, and the rule files in skills/rules/ first, and follow them:
  https://github.com/raphaelsalaja/userinterface-wiki/tree/main/skills
  Report each violation in file:line format with a suggested fix.
  ```

- [ux-audit](https://github.com/jezweb/claude-skills/tree/main/plugins/dev-tools/skills/ux-audit) — An agent skill that walks through a live web app as a real user, requiring proof of interaction, to find usability and behavioral bugs that static reviews miss.
  > 推荐理由：像真实用户一样在线上应用里点击、输入、操作，并要求留下交互证据才给结论，同时检查无障碍（axe-core）、性能预算和控制台错误，适合找出只看截图容易漏掉的流程和交互问题。
  > Pricing: MIT 开源免费
  > 注意：官方 Skill 名是 ux-audit，来源仓库 https://github.com/jezweb/claude-skills，作者 Jeremy Dawes（Jezweb）。规范 URL 用技能目录 https://github.com/jezweb/claude-skills/tree/main/plugins/dev-tools/skills/ux-audit。许可：MIT。通过 Claude Code 插件安装：/plugin marketplace add jezweb/claude-skills，然后 /plugin install dev-tools@jezweb-skills。按维护者意见，本条 prompt 只写简短用法，并附上游技能目录链接；完整 SKILL.md 及技能附带的参考文件见该链接。技能在各阶段大量引用同目录 references/ 下的 22 个文件（交互记录、报告模板、场景测试、压力测试等），这些文件都在上游技能目录。frontmatter 写了 compatibility: claude-code-only，即面向 Claude Code。同仓库共 63 个 SKILL.md（含 archive），本条只收 ux-audit。来源是 Ian（@ianneo_ai）整理的 Topinspo Skills 页 Review 分类 https://www.topinspo.design/skills?category=Review；按维护者意见先收进 Skills，之后会重新整理分类。2026-12-23 GitHub 显示该仓库约 1,159 star，这是当天计数，不要写成永久数字。

  ```
  Use the ux-audit skill to walk through the target live web app as a real user, clicking and navigating, to find usability and behavioral bugs static reviews miss.
  Read the full SKILL.md and the files in its references/ folder first, and follow them:
  https://github.com/jezweb/claude-skills/tree/main/plugins/dev-tools/skills/ux-audit
  Only report findings backed by proof of interaction, and include accessibility and performance checks.
  ```

- [ux-heuristics](https://github.com/wondelai/skills/tree/main/ux-heuristics) — An agent skill that evaluates interface usability with heuristic analysis based on Krug's principles and Nielsen's 10 heuristics, with severity ratings.
  > 推荐理由：按 Krug 的可用性法则和尼尔森十大可用性原则做启发式走查，给问题标注严重度，并覆盖 dark pattern 识别和无障碍，适合系统性检查产品是否好用。
  > Pricing: MIT 开源免费
  > 注意：官方 Skill 名是 ux-heuristics，来源仓库 https://github.com/wondelai/skills，作者 wondelai。规范 URL 用技能目录 https://github.com/wondelai/skills/tree/main/ux-heuristics。许可：MIT。安装命令为 npx skills add wondelai/skills/ux-heuristics --global，也可通过 Claude Code 插件 ux-design@wondelai-skills 安装。按维护者意见，本条 prompt 只写简短用法，并附上游技能目录链接；完整 SKILL.md 及技能附带的参考文件见该链接。技能在需要完整方法、审查模板、WCAG 清单、文化差异、原则冲突和深色模式诱导细节时会引用同目录 references/ 下的 7 个文件，这些文件都在上游技能目录。与 refactoring-ui、design-everyday-things 同属 wondelai/skills，三条分开收录。来源是 Ian（@ianneo_ai）整理的 Topinspo Skills 页 Review 分类 https://www.topinspo.design/skills?category=Review；按维护者意见先收进 Skills，之后会重新整理分类。2026-12-23 GitHub 显示该仓库约 3,765 star，这是当天计数，不要写成永久数字。

  ```
  Use the ux-heuristics skill to evaluate the usability of the target interface with Krug's principles and Nielsen's 10 usability heuristics.
  Read the full SKILL.md and the files in its references/ folder first, and follow them:
  https://github.com/wondelai/skills/tree/main/ux-heuristics
  Give each problem a severity rating, and also flag dark patterns and accessibility issues.
  ```

- [visual-emphasis-and-hierarchy](https://github.com/dembrandt/dembrandt-skills/tree/main/skills/visual-emphasis-and-hierarchy) — An agent skill on visual emphasis and hierarchy: using size, color, weight, and position to mark what matters most and keep one primary action per view.
  > 推荐理由：讲清如何用大小、颜色、字重、位置和留白突出最重要的内容和主操作，并强调每个视图只保留一个主操作，适合设计或检查按钮组、CTA、卡片和仪表盘的视觉层级。
  > Pricing: MIT 开源免费
  > 注意：官方 Skill 名是 visual-emphasis-and-hierarchy，来源仓库 https://github.com/dembrandt/dembrandt-skills，作者 Dembrandt。规范 URL 用技能目录 https://github.com/dembrandt/dembrandt-skills/tree/main/skills/visual-emphasis-and-hierarchy。许可：MIT。安装命令为 npx skills add dembrandt/dembrandt-skills --all，也可作为 Claude Code 插件安装。按维护者意见，本条 prompt 只写简短用法，并附上游技能目录链接；完整 SKILL.md 见该链接。技能目录只有 SKILL.md，没有附带参考文件。它更偏设计与实现时的层级指导，frontmatter 也以设计按钮组、CTA 等场景为触发条件，不完全是走查工具。仓库同时有 skills/ 和 dist/skills/ 两份，本条 url 用 skills/ 下的目录。来源是 Ian（@ianneo_ai）整理的 Topinspo Skills 页 Review 分类 https://www.topinspo.design/skills?category=Review；按维护者意见先收进 Skills，之后会重新整理分类。2026-12-23 GitHub 显示该仓库约 265 star，这是当天计数，不要写成永久数字。

  ```
  Use the visual-emphasis-and-hierarchy skill to review the target view's visual emphasis and hierarchy: how size, color, weight, position, and spacing mark what matters most.
  Read the full SKILL.md first and follow its guidance:
  https://github.com/dembrandt/dembrandt-skills/tree/main/skills/visual-emphasis-and-hierarchy
  Check that each view has one clear primary action, and suggest specific changes where emphasis is weak or competing.
  ```

- [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) — An agent skill that reviews UI code against Vercel's Web Interface Guidelines and reports findings line by line in file:line format.
  > 推荐理由：对照 Vercel 的 Web Interface Guidelines 逐个文件检查界面代码，按 file:line 格式列出问题，适合在代码层面系统排查无障碍、交互和界面规范问题。
  > Pricing: README 标注 MIT，免费
  > 注意：官方 Skill 名是 web-design-guidelines，来源仓库 https://github.com/vercel-labs/agent-skills，作者 Vercel Labs。规范 URL 用技能目录 https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines。许可：仓库 README 写 MIT，但没有 LICENSE 文件。安装命令为 npx skills add vercel-labs/agent-skills。按维护者意见，本条 prompt 只写简短用法，并附上游技能目录链接；完整 SKILL.md 及技能附带的参考文件见该链接。技能要求每次审查前先读取同目录的 references/command.md（内置的规范快照，固定到 vercel-labs/web-interface-guidelines 的某个提交，约 8 KB），并写明不要从网络拉取规则；该文件在上游技能目录，完整规则需从那里获取。许可：仓库没有 LICENSE 文件，GitHub 也未识别出许可，README 的 License 一节写的是 MIT，不要写成 GitHub 已标注 MIT。同仓库还有 react-best-practices 等 8 个 Skill，本条只收 web-design-guidelines。来源是 Ian（@ianneo_ai）整理的 Topinspo Skills 页 Review 分类 https://www.topinspo.design/skills?category=Review；按维护者意见先收进 Skills，之后会重新整理分类。2026-12-23 GitHub 显示该仓库约 36,265 star，这是当天计数，不要写成永久数字。

  ```
  Use the web-design-guidelines skill to review the target UI code against Vercel's Web Interface Guidelines.
  Read the full SKILL.md and its bundled guidelines at references/command.md first, and follow them:
  https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines
  Check the files I specify against all rules, and report findings in the terse file:line format.
  ```

- [web-quality-audit](https://github.com/addyosmani/web-quality-skills/tree/main/skills/web-quality-audit) — An agent skill that runs an evidence-led web quality audit covering performance, accessibility, SEO, best practices, and agentic browsing.
  > 推荐理由：基于 Lighthouse 等度量方式，从性能、无障碍、SEO、最佳实践和 agentic browsing 几个方面对网页做有证据的质量审计并按严重度输出，适合上线前整体体检。
  > Pricing: MIT 开源免费
  > 注意：官方 Skill 名是 web-quality-audit，来源仓库 https://github.com/addyosmani/web-quality-skills，作者 Addy Osmani。规范 URL 用技能目录 https://github.com/addyosmani/web-quality-skills/tree/main/skills/web-quality-audit。许可：MIT。安装命令为 npx skills add addyosmani/web-quality-skills，也可作为 Claude Code 插件安装。按维护者意见，本条 prompt 只写简短用法，并附上游技能目录链接；完整 SKILL.md 及技能附带的参考文件见该链接。页面可运行时要求读取同仓库 ../performance/references/MEASUREMENT.md 采集基线；源码冒烟检查用同目录的 scripts/analyze.sh；文末还链接同仓库的 performance、core-web-vitals、accessibility、seo、best-practices 等 Skill。这些文件都在上游仓库对应目录。README 自称是非官方（unofficial）的 Agent Skills 合集。同仓库共 6 个 Skill，本条只收 web-quality-audit。来源是 Ian（@ianneo_ai）整理的 Topinspo Skills 页 Review 分类 https://www.topinspo.design/skills?category=Review；按维护者意见先收进 Skills，之后会重新整理分类。2026-12-23 GitHub 显示该仓库约 3,356 star，这是当天计数，不要写成永久数字。

  ```
  Use the web-quality-audit skill to run an evidence-led quality audit of the target site or page, covering performance, accessibility, SEO, best practices, and agentic browsing.
  Read the full SKILL.md and the files it points to first, and follow them:
  https://github.com/addyosmani/web-quality-skills/tree/main/skills/web-quality-audit
  Separate measured findings from hypotheses, rank them by user impact, and recommend specific fixes.
  ```

- 视频动作拆解复刻 — A prompt that has an agent extract video frames, analyze motion and easing, then recreate the sequence in HTML and CSS until the frames match.
  > 推荐理由：把参考视频拆成可度量的动作、时长和缓动，再在 HTML/CSS 里复刻并对帧，适合学动效和交待给 Agent 做还原。

  ```
  我传给你一段视频。用 ffmpeg 每隔几毫秒提取一帧，然后按顺序查看。告诉我什么在动、每个动作持续多久、用了什么加速度曲线、每个元素按什么顺序进场。然后用 HTML 和 CSS 重新做出来，再把你的帧和原视频的帧逐一对比，改到看不出差别为止。
  ```
