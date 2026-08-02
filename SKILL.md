---
name: ffmpeg-skill
description: |
    FFmpeg 音视频处理：格式转换、提取音频、视频压缩/减半、去水印(delogo)、裁剪、首帧图/封面、WebP转PNG、PNG序列帧转MOV、视频拼接、添加水印、转GIF、烧录字幕、音频处理、硬件加速。
    TRIGGER: 用户要求处理音视频文件或图片格式转换，或提及 安装ffmpeg、转换格式、提取音频、压缩视频、减半、去水印、裁剪、首帧图、封面、拼接/合并视频、加水印/台标、转GIF、字幕、音量、变速、加速编码 等关键词。
    DO NOT TRIGGER: 与音视频无关的普通文件/文本操作；纯图片创意编辑（调色/抠图）且不涉及格式转换。
    REQUIREMENT: 系统需预装 ffmpeg（检测命令 ffmpeg -version；未安装时按正文第 1 章安装）。
compatibility: 需要系统预装 ffmpeg；硬件加速编码器因平台而异（videotoolbox/nvenc/qsv），不可用时回退 libx264。
metadata:
    version: 2.0.0
---

# 🎬 FFmpeg 实用技能与命令速查手册

## 📑 快速索引

| 需求 | 章节 |
|------|------|
| 安装 FFmpeg | 第 1 章 |
| 基本参数 / `-c copy` / `-map` | 第 2 章 |
| 标准工作流 / 决策规则 | 第 3 章 |
| 格式转换 | 第 4 章 |
| 提取音频 | 第 5 章 |
| 视频裁剪 | 第 6 章 |
| CRF 压缩 | 第 7 章 |
| 减半压缩 | 第 8 章 |
| 去水印 delogo | 第 9 章 |
| WebP 转 PNG | 第 10 章 |
| 首帧图 / 封面 | 第 11 章 |
| 视频拼接 | 第 12 章 |
| 添加水印（图片/文字） | 第 13 章 |
| 视频转 GIF | 第 14 章 |
| 烧录字幕 | 第 15 章 |
| 音频处理（音量/变速） | 第 16 章 |
| 硬件加速编码 | 第 17 章 |
| PNG 序列帧转 MOV | 第 18 章 |
| 输出命名规范 | 第 19 章 |
| 常见错误与解决方案 | 第 20 章 |

## 1. 💻 FFmpeg 安装 (Installation)
根据操作系统，可以通过以下方式快速安装 FFmpeg：

*   **Windows:**
    *   **推荐 (命令行):** 使用 WinGet `winget install ffmpeg` 或 Scoop `scoop install ffmpeg`。
    *   **手动安装:** 访问 FFmpeg 官网下载已编译好的 `.zip` 文件，解压后将 `bin` 文件夹的路径添加到系统的环境变量 `Path` 中。
*   **macOS:**
    *   使用 Homebrew: `brew install ffmpeg`
*   **Linux (Ubuntu/Debian):**
    *   `sudo apt update && sudo apt install ffmpeg`

**验证命令:** `ffmpeg -version`

***

## 2. ⚙️ FFmpeg 基本功能与语法 (Basic Syntax)
FFmpeg 的核心命令逻辑非常简单：
```bash
ffmpeg -i [输入文件] [各种处理参数] [输出文件]
```
**最常用的基础参数：**
*   `-i`：指定输入文件 (Input)。
*   `-c` 或 `-codec`：指定编码器。
*   `-c copy`：**直接复制音视频流**（不重新编码，速度极快且无损）。
*   `-y`：如果输出文件已存在，直接覆盖，不提示（**批量操作时务必加此参数**）。
*   `-vn`：禁用视频流 (Video No)。
*   `-an`：禁用音频流 (Audio No)。
*   `-vf` / `-af`：视频/音频滤镜（如 `scale`、`delogo`、`drawtext`、`subtitles`）。
*   `-filter_complex`：复杂滤镜图，多输入或多个滤镜串联时使用。
*   `-map`：手动选择参与输出的流，如 `-map 0:v:0 -map 1:a:0`（取输入 0 的第 0 路视频 + 输入 1 的第 0 路音频）。

***

## 3. ⚡ 标准工作流与决策规则 (Standard Workflow)

处理任何媒体文件，遵循 5 步流程，可避免大部分命令错误：

**1. 探测输入** — 先执行 ffprobe 获取分辨率/时长/编码/像素格式：
```bash
ffprobe -v error -show_format -show_streams input.mp4
```
据此决策：源音频是 AAC 才能 `-c:a copy` 无损提取（第 5 章）；不知道源分辨率就无法选对 `scale` 参数。

**2. 确认需求** — 用户未说明时按默认策略：画质优先 CRF 18-23，体积优先 CRF 28-30；"压缩"指画质还是体积有歧义时先问一句。

**3. 检查编码器** — 执行前确认编码器存在，避免 `Unknown encoder`：
```bash
ffmpeg -hide_banner -encoders | grep -E "libx264|libmp3lame|prores_ks"
```
缺失时按第 20 章处理；追求速度可改用第 17 章硬件编码器。

**4. 执行转换** — 铁律：
- 路径含空格/中文**必须加引号**：`ffmpeg -i "我的 视频.mp4" ...`
- 批量操作务必加 `-y` 避免卡在覆盖确认
- 输出统一放 `output/` 目录，命名见第 19 章

**5. 验证输出** — 转换后用 ffprobe 对比时长/分辨率/流，不要只信 exit code：
```bash
ffprobe -v error -show_format -show_streams output.mp4
```
时长明显不符（裁剪/压缩时）说明参数用错，回到第 1 步排查。

## 4. 🔄 格式转换 (Format Conversion)
格式转换是最常见的需求，分为“重新编码”和“不重新编码”两种。

**A. 智能转换（重新编码）**
FFmpeg 会根据输出文件的后缀名自动选择合适的编码器（例如 MOV 转 MP4）：
```bash
ffmpeg -i input.mov output.mp4
```

**B. 极速无损封装（不重新编码）**
如果仅仅是更改文件容器（比如从 `mov` 变成 `mp4`），使用 `-c copy` 可以做到秒转：
```bash
ffmpeg -i input.mov -c copy output.mp4
```

***

## 5. 🎵 提取音频 (Extract Audio)
从视频中单独把声音抽离出来。

**A. 提取并转换为 MP3 格式：**
```bash
ffmpeg -i input.mp4 -vn -c:a libmp3lame -q:a 2 -b:a 128k output.mp3
```
*(注：`-vn` 去掉视频，`-c:a libmp3lame` 指定 MP3 编码器，`-q:a 2` 设置高质量动态码率)*

**B. 无损提取原始音频（例如原视频音频是 AAC）：**
```bash
ffmpeg -i input.mp4 -vn -c:a copy output.aac
```
> 💡 前提：先用 ffprobe 确认源音频编码。若源是 AAC/MP3 可直接 `-c:a copy`；若是 AC3/FLAC 等，`-c:a copy` 会保留原编码，输出后缀应与原编码一致（如 `.ac3`），否则需要重编码。


## 6. ✂️ 视频裁剪 (Video Trimming)
截取视频的指定时间段。

**方式 A：指定起止时间（无损快速裁剪）**
```bash
ffmpeg -ss 00:01:30 -to 00:03:45 -i input.mp4 -c copy output.mp4
```
- `-ss`/`-to` 放在 `-i` **前** = 输入流定位（seek），速度极快
- `-c copy` 不重编码，但起点自动对齐到最近关键帧，可能有 1-2 秒误差
- 裁掉开头、保留到结尾：`ffmpeg -ss 00:01:30 -i input.mp4 -c copy output.mp4`

**方式 B：指定时长**
```bash
ffmpeg -ss 00:01:00 -t 60 -i input.mp4 -c copy output.mp4
```
- `-t 60` — 从开始时间截取 60 秒

**方式 C：帧级精确裁剪（重新编码）**
```bash
ffmpeg -i input.mp4 -ss 00:01:30 -to 00:03:45 -c:v libx264 -c:a aac output.mp4
```
- `-ss` 放在 `-i` **后** = 输出流定位，逐帧解码，帧级精确但速度慢




-------


## 7. 🗜️ 使用 `-crf` 压缩视频 (Video Compression)
**CRF (Constant Rate Factor, 固定质量因子)** 是控制画质和文件大小的最佳方式。
*   **取值范围**：`0` 到 `51`。数值越小，画质越好文件越大。
*   **推荐值**：`18` 到 `28` 之间。默认值是 `23`。通常设为 `30` 可以明显压缩文件且肉眼画质损失可接受。

**压缩命令示例：**
```bash
ffmpeg -i input.mp4 -vcodec libx264 -tag:v avc1 -movflags faststart -crf 30 -preset superfast -c:a copy output.mp4
```
*(注：`-preset` 控制编码速度，速度越慢，相同 CRF 下的文件压得越小。保留原音频用 `-c:a copy`)*

***


## 8. 📐 减半压缩 (Half Resolution Compression)
将视频分辨率缩小一半，并使用 CRF 30 压缩，显著减小文件体积。

**命令：**
```bash
ffmpeg -i input.mp4 -vf "scale=iw/2:ih/2" -vcodec libx264 -tag:v avc1 -movflags faststart -crf 30 -preset superfast -c:a copy output.mp4
```

**说明：**
- `scale=iw/2:ih/2` — 宽高各减半
- `-crf 30` — 较高压缩率，画质可接受
- `-c:a copy` — 音频直接复制不重编码

***

## 9. 🧽 delogo 指定区域去水印 (Remove Watermark)
使用 `delogo` 滤镜可以通过周围像素的插值来模糊掉指定区域的水印（打马赛克效果）。

**语法公式：** `-vf "delogo=x=横坐标:y=纵坐标:w=宽度:h=高度"`

**示例命令：**
假设视频里水印在距离左边 `50` 像素，距离顶部 `30` 像素的地方，水印本身宽 `120` 像素，高 `40` 像素：
```bash
ffmpeg -i input.mp4 -vf "delogo=x=50:y=30:w=120:h=40" -c:a copy output.mp4
```

### 🎯 快速获取 delogo 参数（推荐）

**第一步：获取视频截图**
用户需要先提供视频截图，有两种方式：
- 方式 A：使用 FFmpeg 截图（推荐）
  ```bash
  ffmpeg -i input.mp4 -ss 00:00:05 -frames:v 1 screenshot.png
  ```
  （`-ss` 指定时间点，`-frames:v 1` 只截取一帧）
- 方式 B：用播放器播放视频，手动截图

**第二步：打开 delogo 参数提取工具**
请用户提供截图后，使用本 skill 内置的 delogo 工具来框选水印区域，自动获取参数：

> 📂 **工具查找路径（按优先级）：**
> 1. 当前项目目录：`./.claude/skills/ffmpeg-skill/delogo.html`
> 2. 用户全局目录：
>    - macOS/Linux: `~/.claude/skills/ffmpeg-skill/delogo.html`
>    - Windows: `%USERPROFILE%\.claude\skills\ffmpeg-skill\delogo.html`
> 3. 本 skill 目录：与 `SKILL.md` 同级的 `delogo.html`
>
> 💡 **使用方法：** 请在浏览器中打开此 HTML 文件，上传视频截图，然后用鼠标拖拽框选水印区域，工具会自动生成 `delogo=x=X:y=Y:w=W:h=H` 参数。
>
> ⚠️ 如果找不到工具文件，可使用手动找准坐标的方式（见下方技巧）。

**第三步：用户回传参数**
用户框选完成后，将工具生成的参数（如 `delogo=x=50:y=30:w=120:h=40`）发回给大模型。

**第四步：生成最终命令**
大模型根据用户提供的参数，生成完整的 FFmpeg 命令：
```bash
ffmpeg -i input.mp4 -vf "delogo=x=50:y=30:w=120:h=40" -c:a copy output.mp4
```

---

**💡 手动找准坐标的小技巧：**
1. 用播放器播放视频，截图一张。
2. 把截图放进”画图”工具 (Windows Paint) 或 Photoshop 等图像编辑软件。
3. 把鼠标指针移到水印的左上角，查看软件底部状态栏显示的 `x, y` 坐标。
4. 框选水印区域，查看对应的 `w` (宽) 和 `h` (高)。

***

## 10. 🖼️ WebP 转 PNG (WebP to PNG)
将 WebP 格式图片转换为 PNG 格式。

**基本转换：**
```bash
ffmpeg -i input.webp output.png
```

**批量转换：**
```bash
# macOS/Linux
for f in *.webp; do ffmpeg -y -i "$f" "${f%.webp}.png"; done

# Windows CMD
for %f in (*.webp) do ffmpeg -y -i "%f" "%~dpnf.png"

# Windows PowerShell
Get-ChildItem *.webp | ForEach-Object { ffmpeg -y -i $_.FullName "$($_.DirectoryName)\$($_.BaseName).png" }
```

***

## 11. 🖼️ 首帧图与封面设置 (Cover & Thumbnail)

**A. 提取视频首帧作为封面图：**
```bash
ffmpeg -ss 0 -i input.mp4 -frames:v 1 -q:v 2 output/video_cover.jpg
```
- `-ss 0` 放在 `-i` 前，快速定位到视频开头
- `-frames:v 1` — 只输出 1 帧
- `-q:v 2` — JPEG 高质量（范围 2-31，数值越小质量越高；输出 PNG 时去掉此项）

**B. 提取任意时间点截图：**
```bash
ffmpeg -ss 00:01:30 -i input.mp4 -frames:v 1 -q:v 2 output/video_shot_1m30s.jpg
```
> 💡 `-ss` 放在 `-i` 前是快速 seek（秒级定位，适合截图/封面）；放在 `-i` 后是精确 seek（帧级精确，速度慢）。

**C. 批量提取多张截图：**
```bash
mkdir -p output && for t in 00:00:05 00:00:30 00:01:00; do ffmpeg -y -ss "$t" -i input.mp4 -frames:v 1 -q:v 2 "output/shot_${t//:/_}.jpg"; done
```

**D. 将封面图嵌入视频（MKV attached_pic）：**
```bash
ffmpeg -i input.mkv -i cover.jpg -map 0 -map 1 -c copy -disposition:v:1 attached_pic output_cover.mkv
```
> ⚠️ MP4 容器不支持 attached_pic 封面，需要封面建议用 MKV，或直接替换首帧（方式 A 提取首帧 → 编辑 → 拼回视频）。

***

## 12. 🎬 视频拼接 (Concatenate Videos)

**方式 A：无损拼接（同编码/同参数，推荐）** — concat demuxer
```bash
# 1. 先创建列表文件 list.txt（每行一个，路径需加引号）：
#    file 'video1.mp4'
#    file 'video2.mp4'
ffmpeg -f concat -safe 0 -i list.txt -c copy output.mp4
```
- 各输入必须编码、分辨率、帧率、音频参数一致，否则会跳帧/音画不同步
- Windows 下 list.txt 需 UTF-8 编码；路径含特殊字符时保留 `-safe 0`

**方式 B：重编码拼接（格式不一致时）** — concat 滤镜
```bash
ffmpeg -i video1.mp4 -i video2.mp4 -filter_complex "[0:v][0:a][1:v][1:a]concat=n=2:v=1:a=1[v][a]" -map "[v]" -map "[a]" output.mp4
```
- 自动统一分辨率/编码/帧率，速度较慢但兼容性最好
- 多个视频时 `n=N`（输入数量），`v=1:a=1` 表示输出 1 路视频 1 路音频

## 13. 💧 添加水印 (Overlay / Watermark)

**A. 图片水印（logo 叠加）：**
```bash
ffmpeg -i input.mp4 -i logo.png -filter_complex "overlay=W-w-20:20" -c:a copy output.mp4
```
- `overlay=X:Y` — 位置坐标（`W`/`w` = 视频/图片宽度，`H`/`h` = 高度）
- 常用位置：左上 `20:20`；右上 `W-w-20:20`；左下 `20:H-h-20`；右下 `W-w-20:H-h-20`；居中 `(W-w)/2:(H-h)/2`
- logo 全程出现：输入加 `-stream_loop -1`：`ffmpeg -stream_loop -1 -i logo.png -i input.mp4 -filter_complex "overlay=20:20" -c:a copy output.mp4`

**B. 文字水印（drawtext 滤镜）：**
```bash
ffmpeg -i input.mp4 -vf "drawtext=text='我的水印':fontfile=/System/Library/Fonts/PingFang.ttc:fontsize=24:fontcolor=white@0.6:x=w-tw-20:y=20" -c:a copy output.mp4
```
- 字体路径：macOS 中文 `/System/Library/Fonts/PingFang.ttc`；Windows `C\:/Windows/Fonts/msyh.ttc`（冒号要转义成 `\:`）
- 透明度 `fontcolor=white@0.6`；加描边 `borderw=2:bordercolor=black`
- 时间戳水印：`text='%{pts\:hms}'`
> ⚠️ `drawtext` 需要 FFmpeg 编译时包含 libfreetype。报错 `No such filter: 'drawtext'` 时，用 `ffmpeg -filters | grep drawtext` 确认；缺失时可改用图片水印（把文字在作图软件里做成透明 PNG，按 A 方式 overlay）或重装完整版 ffmpeg。

## 14. 🎞️ 视频转 GIF (Video to GIF)

**标准两步法（画质最佳，无色彩断层）：**
```bash
# 第一步：截取片段生成调色板
ffmpeg -y -ss 0 -t 5 -i input.mp4 -vf "fps=15,scale=480:-1:flags=lanczos,palettegen" palette.png
# 第二步：用调色板输出 GIF
ffmpeg -y -ss 0 -t 5 -i input.mp4 -i palette.png -filter_complex "fps=15,scale=480:-1:flags=lanczos[x];[x][1:v]paletteuse" output.gif
```
- `fps=15` 帧率、`scale=480:-1` 宽 480 高自适应、`-t 5` 取前 5 秒
- 偷懒直接转会有明显色带：`ffmpeg -i input.mp4 output.gif`（不推荐）
- 无限循环为 GIF 默认行为（`-loop 0`）

## 15. 📝 字幕烧录 (Burn Subtitles)

```bash
ffmpeg -i input.mp4 -vf "subtitles=sub.srt" -c:a copy output.mp4
```
- 字幕文件需 UTF-8 编码；Windows 路径冒号转义：`subtitles=C\:/subs/sub.srt`
- 中文样式：`subtitles=sub.srt:force_style='FontName=Microsoft YaHei,FontSize=20,PrimaryColour=&H00FFFFFF,Outline=2'`
- 烧录（压进画面像素，无法关闭）与"外挂字幕"（播放器可选）不同
> ⚠️ `subtitles` 滤镜需要 libass 支持。报错时先用 `ffmpeg -filters | grep subtitles` 确认；不可用则需安装带 libass 的完整版 ffmpeg（macOS: `brew install ffmpeg` 默认含；Windows 装 Full 版），或把 srt 转成带透明通道的 PNG 序列后 overlay。

## 16. 🔊 音频处理 (Audio Processing)

**A. 音量归一化（-14 LUFS，符合主流平台标准）：**
```bash
ffmpeg -i input.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=11 -c:v copy output.mp4
```

**B. 简单音量调节：**
```bash
ffmpeg -i input.mp4 -af "volume=2.0" -c:v copy output.mp4   # 2 倍音量
ffmpeg -i input.mp4 -af "volume=0.5" -c:v copy output.mp4   # 半音量
```

**C. 倍速播放（视频+音频同步）：**
```bash
ffmpeg -i input.mp4 -filter_complex "[0:v]setpts=0.5*PTS[v];[0:a]atempo=2.0[a]" -map "[v]" -map "[a]" output.mp4
```
- 2 倍速：`setpts=0.5*PTS` + `atempo=2.0`；1.5 倍速：`setpts=0.667*PTS` + `atempo=1.5`
- `atempo` 有效范围 0.5-2.0，想更快需串联两次 `atempo=2.0,atempo=2.0`

## 17. 🚀 硬件加速编码 (Hardware Acceleration)

libx264 软件编码长视频很慢；现代设备可用硬件编码提速 5-10 倍（画质略降、文件略大）。

| 平台 | 编码器 | 示例参数 |
|------|--------|---------|
| macOS（Intel/Apple Silicon） | `h264_videotoolbox` | `-c:v h264_videotoolbox -b:v 5M` |
| Windows/Linux（NVIDIA 显卡） | `h264_nvenc` | `-c:v h264_nvenc -cq 23` |
| Windows（Intel 核显） | `h264_qsv` | `-c:v h264_qsv -global_quality 23` |
| Linux（VAAPI） | `h264_vaapi` | `-vaapi_device /dev/dri/renderD128 -c:v h264_vaapi` |

**macOS 硬件压缩示例：**
```bash
ffmpeg -i input.mp4 -c:v h264_videotoolbox -b:v 5M -tag:v avc1 -c:a copy output.mp4
```
- 硬件编码不支持 `-crf`，用码率 `-b:v` 或质量参数控制画质
- 可用性检查：`ffmpeg -hide_banner -encoders | grep -E "videotoolbox|nvenc|qsv"`
- 编码器不存在时回退软件编码 `libx264`（第 7 章）

## 18. 🎞️ PNG 序列帧转 MOV (PNG Sequence to MOV)
将 PNG 序列帧转换为带 Alpha 通道的 MOV 视频（ProRes 4444 编码）。

**基本命令：**
```bash
ffmpeg -framerate 24 -start_number 1 -i "%04d.png" -vcodec prores_ks -profile:v 4444 -pix_fmt yuva444p10le -alpha_bits 8 -y output.mov
```
> ⚠️ 默认从 0000 开始，如果序列从 0001 开始需加 `-start_number 1`

**参数说明：**
- `-framerate 24` — 帧率（根据实际需要调整，常用 24/25/30）
- `-i "%04d.png"` — 输入文件名模式（0001.png, 0002.png...）
- `-vcodec prores_ks` — ProRes 编码器
- `-profile:v 4444` — ProRes 4444 配置（支持 Alpha 通道）
- `-pix_fmt yuva444p10le` — 像素格式（含 Alpha 的 10bit）
- `-alpha_bits 8` — Alpha 通道 8bit

**起始帧非 0001 的情况：**
```bash
ffmpeg -framerate 24 -start_number 100 -i "%04d.png" -vcodec prores_ks -profile:v 4444 -pix_fmt yuva444p10le -alpha_bits 8 -y output.mov
```

***

## 19. 📋 输出命名规范 (Output Naming Convention)

**所有输出文件统一保存到 `output/` 目录下。** 执行命令前先确保目录存在：
```bash
mkdir -p output
```

命名模式（便于识别处理方式）：

| 处理类型 | 命名格式 | 示例 |
|---------|---------|------|
| 格式转换 | `原名_新格式` | `video.mp4` → `output/video.mov` |
| 裁剪 | `原名_trim_ss-to` | `video.mp4` → `output/video_trim_1m30s-to-3m45s.mp4` |
| 首帧图/截图 | `原名_cover` / `原名_shot_时间点` | `video.mp4` → `output/video_cover.jpg` |
| 拼接 | `原名_concat` | `video1+video2` → `output/video_concat.mp4` |
| 加水印 | `原名_wm` | `video.mp4` → `output/video_wm.mp4` |
| 转 GIF | `原名` | `video.mp4` → `output/video.gif` |
| 音频处理 | `原名_audio` | `video.mp4` → `output/video_audio.m4a` |

***

## 20. ❌ 常见错误与解决方案 (Common Errors)

| 错误信息 | 原因 | 解决方案 |
|---------|------|---------|
| `Unknown encoder 'libx264'` | FFmpeg 编译时未包含 x264 | macOS: `brew install ffmpeg`；Windows: 使用 WinGet/Scoop 重新安装完整版 |
| `No such file or directory` | 输入文件路径错误 | 检查文件名和路径，使用绝对路径（Windows 路径用 `\` 或 `/`） |
| `Permission denied` | 无权写入输出目录 | 更换输出路径到用户目录（如桌面） |
| `Invalid data found when processing input` | 输入文件损坏或格式不支持 | 用 `ffprobe input.mp4` 检查文件信息 |
| `Output file is empty` | 编码器不支持当前参数 | 检查编码器支持的像素格式和分辨率 |
| `Stream specifier matches no streams` | 指定的流不存在 | 用 `ffprobe` 查看流信息，调整 `-map` 参数 |
| `No such filter: 'drawtext'` | FFmpeg 编译时未包含 libfreetype | `ffmpeg -filters \| grep drawtext` 确认；改用图片水印 overlay 或安装完整版（见第 13 章） |
| `subtitles` 报错或滤镜缺失 | FFmpeg 编译时未包含 libass | `ffmpeg -filters \| grep subtitles` 确认；安装带 libass 的完整版（见第 15 章） |

**调试技巧：**
```bash
# 查看详细错误信息（跨平台通用）
ffmpeg -i input.mp4 ... 2>&1

# 检查文件信息
ffprobe -v error -show_format -show_streams input.mp4
```