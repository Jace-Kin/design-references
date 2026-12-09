# 设计参考 70 站 · 视频三集

三集视频，1920×1080，中文旁白，真实首屏截图。每集 6–8 分钟，按类别组织；单站旁白取自对应报告的「只学一件事」，幻灯片要点取自「三条落地数值」。

| 集 | 主题 | 站数 | 时长 | 成片 | 字幕 |
|---|---|---|---|---|---|
| EP1 | 灵感入口与判断力 | 19 | 6:24 | `EP1.mp4` | `EP1.srt` |
| EP2 | 编辑、字体与杂志 | 29 | 7:03 | `EP2.mp4` | `EP2.srt` |
| EP3 | 产品、动效与工作室 | 22 | 6:19 | `EP3.mp4` | `EP3.srt` |

## 每集结构

- 封面：标题 + 副标题 + 三个板块。
- 分区页：每个类别一张，标出站数与要解决的问题。
- 单站页：左文右图；左侧是站点名、URL、一句话定位、三条落地数值；右侧是 1600×1000 首屏截图。
- 结尾页：本集覆盖数 + 报告文件指向 + 下一集预告。
- 右下角编号 + 底部进度条，便于定位。

## 旁白与字幕

- 音色：Edge TTS 中文男声（Yunxi），rate -8%。
- EP1/EP3 的旁白 = 一句话定位 + 「只学一件事」；EP2 只用「只学一件事」，节奏更紧。
- 字幕与音频逐页对齐，每页末尾留 0.8 秒（0.35 秒起播延迟 + 0.45 秒尾部留白）。

## 目录

```
video/
├── ep1/
│   ├── slides.json      # 镜头表：类型/标题/要点/旁白
│   ├── frames/          # 1920×1080 PNG + 每页 HTML
│   ├── audio/           # 每页中文旁白 MP3
│   ├── segments/        # 每页 mp4 片段
│   ├── EP1.mp4          # 成片
│   └── EP1.srt          # 字幕
├── ep2/ …
└── ep3/ …
```

## 重新生成

在 `design-references/` 目录下依次执行：

```bash
node .tools/make-slides.mjs      # 从报告抽取旁白与要点，生成 slides.json
python .tools/tts.py             # Edge TTS 生成每页旁白（需要联网）
node .tools/render-slides.mjs    # Playwright 渲染 84 张 1920×1080 幻灯片
node .tools/build-video.mjs      # ffmpeg 逐页合成 + concat
node .tools/make-srt.mjs         # 生成 SRT 字幕
```

依赖：本机 Chrome、ffmpeg、Python `edge-tts`、Node `playwright-core`（在 `.tools/` 下）。只想重录某一集时，改 `video/epX/slides.json` 后重跑 tts/render/build；`build-video.mjs` 默认跳过已有片段，加 `--force` 可重编。

## 说明

- 截图来自 2026-12-09 的抓取；Awwwards、Typewolf、Khoi Vinh 三站为 mShots 回退截图。
- 视频是“索引 + 记忆点”，不是报告的朗读版；完整论证在 `sites/` 的 7 篇报告里。
- 背景无音乐；如需配乐，可在 `build-video.mjs` 的 concat 后加一条低音量 ambient 轨。
