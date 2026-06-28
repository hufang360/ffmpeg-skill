---
name: ffmpeg-skill
description: |
    FFmpeg 音视频综合处理技能。支持格式转换、音频提取、视频压缩、去水印、裁剪、封面设置、序列帧转视频等操作。
    触发词：安装ffmpeg、转换格式、提取音频、压缩视频、去水印、裁剪、首帧图、序列帧转mov
---

# 🎬 FFmpeg 实用技能与命令速查手册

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

***

## 3. 🔄 格式转换 (Format Conversion)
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

## 4. 🎵 提取音频 (Extract Audio)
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

***

## 5. 🗜️ 使用 `-crf` 压缩视频 (Video Compression)
**CRF (Constant Rate Factor, 固定质量因子)** 是控制画质和文件大小的最佳方式。
*   **取值范围**：`0` 到 `51`。数值越小，画质越好文件越大。
*   **推荐值**：`18` 到 `28` 之间。默认值是 `23`。通常设为 `30` 可以明显压缩文件且肉眼画质损失可接受。

**压缩命令示例：**
```bash
ffmpeg -i input.mp4 -vcodec libx264 -tag:v avc1 -movflags faststart -crf 30 -preset superfast -c:a copy output.mp4
```
*(注：`-preset` 控制编码速度，速度越慢，相同 CRF 下的文件压得越小。保留原音频用 `-c:a copy`)*

***

## 6. 🧽 delogo 指定区域去水印 (Remove Watermark)
使用 `delogo` 滤镜可以通过周围像素的插值来模糊掉指定区域的水印（打马赛克效果）。

**语法公式：** `-vf “delogo=x=横坐标:y=纵坐标:w=宽度:h=高度”`

**示例命令：**
假设视频里水印在距离左边 `50` 像素，距离顶部 `30` 像素的地方，水印本身宽 `120` 像素，高 `40` 像素：
```bash
ffmpeg -i input.mp4 -vf “delogo=x=50:y=30:w=120:h=40” -c:a copy output.mp4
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
ffmpeg -i input.mp4 -vf “delogo=x=50:y=30:w=120:h=40” -c:a copy output.mp4
```

---

**💡 手动找准坐标的小技巧：**
1. 用播放器播放视频，截图一张。
2. 把截图放进”画图”工具 (Windows Paint) 或 Photoshop 等图像编辑软件。
3. 把鼠标指针移到水印的左上角，查看软件底部状态栏显示的 `x, y` 坐标。
4. 框选水印区域，查看对应的 `w` (宽) 和 `h` (高)。

***

## 7. 🖼️ WebP 转 PNG (WebP to PNG)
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

## 8. 📐 减半压缩 (Half Resolution Compression)
将视频分辨率缩小一半，并使用 CRF 30 压缩，显著减小文件体积。

**命令：**
```bash
ffmpeg -i input.mp4 -vf “scale=iw/2:ih/2” -vcodec libx264 -tag:v avc1 -movflags faststart -crf 30 -preset superfast -c:a copy output.mp4
```

**说明：**
- `scale=iw/2:ih/2` — 宽高各减半
- `-crf 30` — 较高压缩率，画质可接受
- `-c:a copy` — 音频直接复制不重编码

***

## 9. ✂️ 视频裁剪 (Video Trimming)
截取视频的指定时间段。

**方式 A：指定起止时间（精确）**
```bash
ffmpeg -i input.mp4 -ss 00:01:30 -to 00:03:45 -c copy output.mp4
```
- `-ss` — 开始时间
- `-to` — 结束时间
- `-c copy` — 无损裁剪（关键帧对齐时）

**方式 B：指定时长**
```bash
ffmpeg -i input.mp4 -ss 00:01:00 -t 60 -c copy output.mp4
```
- `-t 60` — 从开始时间截取 60 秒

**方式 C：精确裁剪（重新编码，确保帧精确）**
```bash
ffmpeg -i input.mp4 -ss 00:01:30 -to 00:03:45 -c:v libx264 -c:a aac output.mp4
```

***

## 10. 🎞️ PNG 序列帧转 MOV (PNG Sequence to MOV)
将 PNG 序列帧转换为带 Alpha 通道的 MOV 视频（ProRes 4444 编码）。

**基本命令：**
```bash
ffmpeg -framerate 24 -start_number 1 -i “%04d.png” -vcodec prores_ks -profile:v 4444 -pix_fmt yuva444p10le -alpha_bits 8 -y output.mov
```
> ⚠️ 默认从 0000 开始，如果序列从 0001 开始需加 `-start_number 1`

**参数说明：**
- `-framerate 24` — 帧率（根据实际需要调整，常用 24/25/30）
- `-i “%04d.png”` — 输入文件名模式（0001.png, 0002.png...）
- `-vcodec prores_ks` — ProRes 编码器
- `-profile:v 4444` — ProRes 4444 配置（支持 Alpha 通道）
- `-pix_fmt yuva444p10le` — 像素格式（含 Alpha 的 10bit）
- `-alpha_bits 8` — Alpha 通道 8bit

**起始帧非 0001 的情况：**
```bash
ffmpeg -framerate 24 -start_number 100 -i “%04d.png” -vcodec prores_ks -profile:v 4444 -pix_fmt yuva444p10le -alpha_bits 8 -y output.mov
```

***

## 12. 📋 输出命名规范 (Output Naming Convention)

建议统一使用以下命名模式，便于识别处理方式：

| 处理类型 | 命名格式 | 示例 |
|---------|---------|------|
| 格式转换 | `原名_新格式` | `video.mp4` → `video.mov` |
| 压缩 | `原名_compressed` | `video.mp4` → `video_compressed.mp4` |
| 减半压缩 | `原名_half` | `video.mp4` → `video_half.mp4` |
| 裁剪 | `原名_trim_ss-to` | `video.mp4` → `video_trim_1m30s-to-3m45s.mp4` |
| 去水印 | `原名_delogo` | `video.mp4` → `video_delogo.mp4` |
| 提取音频 | `原名_audio` | `video.mp4` → `video_audio.mp3` |
| 首帧图 | `原名_cover` | `video.mp4` → `video_cover.jpg` |

***

## 13. ❌ 常见错误与解决方案 (Common Errors)

| 错误信息 | 原因 | 解决方案 |
|---------|------|---------|
| `Unknown encoder 'libx264'` | FFmpeg 编译时未包含 x264 | macOS: `brew install ffmpeg`；Windows: 使用 WinGet/Scoop 重新安装完整版 |
| `No such file or directory` | 输入文件路径错误 | 检查文件名和路径，使用绝对路径（Windows 路径用 `\` 或 `/`） |
| `Permission denied` | 无权写入输出目录 | 更换输出路径到用户目录（如桌面） |
| `Invalid data found when processing input` | 输入文件损坏或格式不支持 | 用 `ffprobe input.mp4` 检查文件信息 |
| `Output file is empty` | 编码器不支持当前参数 | 检查编码器支持的像素格式和分辨率 |
| `Stream specifier matches no streams` | 指定的流不存在 | 用 `ffprobe` 查看流信息，调整 `-map` 参数 |

**调试技巧：**
```bash
# 查看详细错误信息（跨平台通用）
ffmpeg -i input.mp4 ... 2>&1

# 检查文件信息
ffprobe -v error -show_format -show_streams input.mp4
```