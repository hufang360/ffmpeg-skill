# 🎬 FFmpeg Skill

FFmpeg 音视频处理技能，让 AI 助手能够理解和生成 FFmpeg 命令。

## 功能概览

| 功能 | 说明 | 触发词示例 |
|------|------|-----------|
| 格式转换 | 视频/音频/图片格式互转 | "转成 mp4"、"webp 转 png" |
| 提取音频 | 从视频中分离音频 | "提取音频"、"转成 mp3" |
| 视频压缩 | CRF 质量压缩 + 减半压缩 | "压缩视频"、"减半压缩" |
| 去水印 | delogo 滤镜模糊指定区域 | "去水印"、"去台标" |
| 视频裁剪 | 截取指定时间段 | "裁剪视频"、"剪 1-3 分钟" |
| 首帧图 | 提取/设置视频封面 | "首帧图"、"设置封面" |
| 序列帧转 MOV | PNG 序列 → ProRes 4444 | "序列帧转 mov" |

## 仓库结构

```
ffmpeg-skill/
├── README.md           # 本文件
├── SKILL.md            # 核心技能文件（命令手册）
├── cases.md            # 使用案例
├── delogo.html    # 去水印参数提取工具
└── samples/            # 示例文件目录
```

## 安装使用

### 1. 安装 FFmpeg

| 系统 | 命令 |
|------|------|
| Windows | `winget install ffmpeg` 或 `scoop install ffmpeg` |
| macOS | `brew install ffmpeg` |
| Linux | `sudo apt install ffmpeg` |

### 2. 安装 Skill

将本目录放置到以下位置之一：

#### Claude Code

```
# 项目级（推荐）
./.claude/skills/ffmpeg-skill/

# 用户全局
~/.claude/skills/ffmpeg-skill/
```

#### Codex

```
# 项目级（推荐）
./.codex/skills/ffmpeg-skill/

# 用户全局
~/.codex/skills/ffmpeg-skill/
```

> 💡 安装后重启 Claude Code 或 Codex 使 skill 生效。

## 🎯 delogo.html 可视化去水印工具

纯前端工具，框选水印区域自动生成 FFmpeg 参数。

**使用流程**

```
截图 → 上传图片 → 框选水印 → 复制参数 → 发给 AI 生成命令
```

**1. 视频截图**
```bash
ffmpeg -i input.mp4 -ss 00:00:05 -frames:v 1 screenshot.png
```

**2. 框选水印**
- 浏览器打开 `delogo.html`
- 拖拽上传截图，鼠标框选水印区域
- 面板显示 `delogo=x=X:y=Y:w=W:h=H` 参数

**3. 将参数发给 AI 生成完整命令**

## 使用案例

| 场景 | 你说 | AI 会 |
|------|------|-------|
| 格式转换 | "帮我把 input.mov 转换成 mp4" | 自动完成格式转换 |
| 提取音频 | "帮我从 video.mp4 里提取音频" | 提取并转换为 mp3 |
| 压缩视频 | "帮我压缩一下 video.mp4" | 减小文件体积，画质不变 |
| 去水印 | "帮我去掉视频里的台标" | 截图→框选→去除水印 |
| 减半压缩 | "帮我把视频尺寸减半" | 分辨率减半并压缩 |
| 裁剪视频 | "帮我剪 1 分 30 秒到 3 分 45 秒" | 截取指定时间段 |
| 设置封面 | "帮我提取视频第一帧作为封面" | 提取首帧图片 |
| WebP 转 PNG | "帮我把 webp 转成 png" | 转换图片格式 |
| 序列帧转视频 | "帮我把 PNG 序列帧合成 MOV" | 合成带透明通道的视频 |


