# 设计参考 70 站：深度分析与迁移指南

> 生成日期：2026-12-09 ｜ 70 个站点 ｜ 7 个类别 ｜ 3 集视频 ｜ 每站 800–1200 字
> 正文合计约 5.8 万汉字（57,673 字），平均每站 824 字，最短 801 字，最长 1,042 字。

> 仓库：https://github.com/Jace-Kin/design-references
> 交互主页（V3.9）：6 种页面版式 + 6 种覆盖式色板转场，源码见 `index-v3.html`

## 交互主页

- 在线访问：https://jace-kin.github.io/design-references/
- 转场录屏（桌面）：[`research/carousel/transitions/v3-transitions.mp4`](research/carousel/transitions/v3-transitions.mp4)
- 转场录屏（移动）：[`research/carousel/transitions/mobile/v3-mobile-transitions.mp4`](research/carousel/transitions/mobile/v3-mobile-transitions.mp4)
- 版式总览：[`research/carousel/layout-sheet.jpg`](research/carousel/layout-sheet.jpg)

首页 ENTER 与内容页之间使用同一套逻辑：旧页固定，目标站名的色板按版式对应的形状盖入，淡出后露出新页。桌面和移动端共用同一套色板、幽灵站名与形状；移动端在色板几乎盖满时切换内容，避免纵向滚动布局跳位。

## 这份报告解决什么

这不是一份“好看的网站清单”，而是一份**可执行的参考库**。每个站都回答四个问题：

1. 它到底做对了什么（不是“好看”，而是具体的字号、栏宽、颜色、结构、动效）。
2. 哪些手法能迁移到中文长文博客，哪些不能。
3. 它的代价是什么（性能、授权、维护、可访问性）。
4. 如果只学一件事，学哪件。

所有分析都附了实测数据：正文/标题字号、行高、字距、栏宽、估算 measure、字体栈、颜色变量、是否 WebGL/视频。数据来自 2026-12-09 的真实抓取（1600×1000 首屏截图 + 计算样式），不是凭印象写的。

## 三种用法

**路径 A：先看结论。** 读这份 README 的“10 条结论”和“必看 20 站”，半小时能建立坐标。

**路径 B：按类别深读。** 进入 `sites/01-galleries.md` 到 `07-motion-media.md`，每篇有类别导语、单站分析、横向对比表。

**路径 C：带着问题查。** 在 `sites.json` 里按 `category`、`tier`、`episode` 筛；或直接看 `assets/screenshots/` 的截图和 `assets/evidence/` 的 JSON 原始数据。

## 七个类别

| 类别 | 站数 | 这一类解决什么问题 | 代表站 | 文件 |
|---|---|---|---|---|
| 画廊与灵感库 | 14 | 从哪里找参考、怎么筛 | Awwwards、Godly、SiteInspire、Httpster、Mobbin | `sites/01-galleries.md` |
| 编辑型个人站与长文 | 14 | 长文怎么排、怎么读 | Craig Mod、Robin Rendle、Steph Ango、Gwern、Ciechanowski | `sites/02-editorial.md` |
| 字体与排印 | 9 | 字号阶、字重、字体搭配 | Grilli Type、Klim、The Type、Fonts In Use | `sites/03-typography.md` |
| 独立杂志与出版 | 6 | 专题怎么编、文章页怎么像书 | Works in Progress、Stripe Press、Noema、Quanta | `sites/04-magazines.md` |
| 产品与品牌站 | 10 | 系统一致性、section 结构、动效 | Stripe、Linear、Vercel、Family、Raycast | `sites/05-product.md` |
| 设计工作室 | 9 | 视觉与交互的上限 | Locomotive、Unseen、Lusion、DIA、Order | `sites/06-studios.md` |
| 动效、媒体与细节库 | 8 | 微交互怎么做、细节去哪查 | Rauno、Emil Kowalski、Josh Comeau、Design Spells | `sites/07-motion-media.md` |

## 必看 20 站

| 站点 | 为什么值得先看 | 等级 |
|---|---|---|
| Craig Mod | 把长文当特刊排，纸墨 token + 多 newsletter 架构 | S |
| Robin Rendle | 年份 + 系列双归档，light-dark() 成对变量 | A |
| Steph Ango | 37em 阅读栏，一行 37 字，极简但精确 | A |
| Gwern | sidenote + 90ch 主栏，超长文的导航系统 | A |
| Bartosz Ciechanowski | 一篇文章一个可操作模型 | S |
| Maggie Appleton | 按成熟度分类的数字花园 | A |
| Increment | 期制杂志：封面、目录、专题 | A |
| The Pudding | 窄文本 + 全宽图表的数据叙事 | A |
| Works in Progress | 栏目一色 + 期制 + 印刷订阅 | S |
| Stripe Press | 文章页 = 书籍页：封面/摘要/目录 | S |
| Grilli Type | 字体绑定颜色索引，展示字紧排 | S |
| Klim Type Foundry | 暗色样本册 + Fonts in use | S |
| Linear | page/prose 双宽度，624px 阅读栏 | S |
| Stripe | 细字重标题 + 文档独立排版 | S |
| Family | 语义色系统 + 弹性动效 | A |
| Locomotive | 作品即首页，80px 标题 | S |
| Unseen Studio | 衬线 + grotesque 双字体 | S |
| Rauno Freiberg | 把交互做成内容 | S |
| Emil Kowalski | 暖白 + 黄色点缀 + 阴影 token | A |
| Design Spells | 按场景分类的微交互图鉴 | A |

## 对博客的 10 条结论

1. **正文**：17–19px / 1.7；中文一行 36–40 字，对应 640–720px。Steph 的 37em、Linear 的 624px 都落在这个区间。
2. **双层宽度**：页面 1100–1200px，正文 640–720px，写成两个 CSS 变量，不要让一个 max-width 管到底。
3. **标题**：40–56px / 1.05–1.1；中文不要用负字距，英文的 -2 ~ -4px 不能直接搬。
4. **颜色**：纸墨 token（paper / ink / rule）+ 一个强调色；暗色用暖灰（#343232 一类），不要纯黑反白。
5. **归档**：至少两条线——年份 + 系列/主题；标签旁写计数，读者知道分类厚度。
6. **长文结构**：题图 + 摘要 + 目录 + 正文 + 相关阅读；Stripe Press 的“书籍页”可以直接借。
7. **动效**：交互反馈 150–250ms；图片灯箱可用 0.39s cubic-bezier(.23,.88,.26,.92)；不做长入场。
8. **字体分工**：正文中文、正文拉丁、等宽三套；标题可加一套展示衬线，但不要超过四套。
9. **图片**：每篇至少一张题图；图注写全来源/年代/说明；技术文配“解释图”而不是截图堆叠。
10. **推荐条目**：一句判断 + 来源/credits；不要只放链接，也不要写长摘要。

## 视频三集

| 集 | 主题 | 站数 | 目标时长 | 文件 |
|---|---|---|---|---|
| EP1 | 灵感入口与判断力（画廊 + 媒体） | 19 | 6–8 分钟 | `video/ep1/` |
| EP2 | 编辑、字体与杂志（长文 + 字体 + 刊物） | 29 | 6–8 分钟 | `video/ep2/` |
| EP3 | 产品、动效与工作室（产品 + 工作室 + 交互） | 22 | 6–8 分钟 | `video/ep3/` |

形式：1920×1080 HTML 幻灯片 + 中文旁白（Edge TTS），真实首屏截图，ffmpeg 合成。每集有封面、分区页、单站页、结尾页；单站旁白取自报告的“只学一件事”，幻灯片列出“三条落地数值”。

## 文件结构

```
design-references/
├── README.md                 # 本文件
├── BRIEF.md                  # 写作规范（模板、证据规则）
├── sites.json                # 70 站元数据：id / 名称 / URL / 类别 / 集数 / 等级
├── sites/                    # 7 篇类别深度报告 + 单站模板
│   ├── 01-galleries.md
│   ├── 02-editorial.md
│   ├── 03-typography.md
│   ├── 04-magazines.md
│   ├── 05-product.md
│   ├── 06-studios.md
│   └── 07-motion-media.md
├── assets/
│   ├── screenshots/          # 70 张首屏截图（1600×1000）
│   ├── evidence/             # 70 份计算样式 JSON
│   └── evidence-digest.md    # 紧凑证据摘要
├── video/                    # 三集视频的脚本、幻灯片、音频、成片
└── index.html                # 可浏览的 70 站索引（带筛选）
```

## 方法与局限

- **采集**：Playwright + 本机 Chrome，1600×1000，等待字体加载后截图；同时读取 body/h1/paragraph 的计算样式、栏宽、字体栈、根 CSS 变量、是否 canvas/video/WebGL。
- **覆盖**：70 站中 67 站拿到有效页面；Awwwards 返回 403、Typewolf 与 Khoi Vinh 的 TLS 连接失败，这三站改用 mShots 截图，分析中明确标注“无实测数据”。
- **证据规则**：字体栈显示为 `sans`、`sans Fallback` 等泛型时，不编造具体字体名；静态截图看不到的动效，标注“无法从静态截图确认”。
- **时效**：站点会改版，2026-12-09 的数据只代表当天。
- **语言**：样本以英文站为主，中文语境样本有限（The Type、Khoi Vinh 等）；中文排版结论是在实测基础上做的本地化推导，不是原站规则。

## 下一步

- 视频 EP1–EP3 的旁白稿、幻灯片、音频与成片都在 `video/` 下，可单独重录某一集。
- 如果要把结论落到博客代码，建议先做三件事：双层宽度变量、正文 18px/1.7 + 栏宽 37em、归档双线（年份 + 系列）。

## 版权与使用

- 文字分析、构建脚本与视频由本仓库作者原创，采用 MIT 许可（见 `LICENSE`）。
- 网站截图、商标、字体样张与视频中的网站画面，版权归原站点或原权利人所有，仅用于评论、研究与教学；引用请注明来源。
- 如需将截图或视频片段用于商业用途，请自行取得原站点授权。
