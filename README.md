# 🎬 FFmpeg Skill

FFmpeg 音视频处理技能，让 AI 助手能直接完成格式转换、提取音频、压缩、去水印、裁剪、封面、拼接、加水印、转 GIF、烧字幕、音频处理等任务，并自动生成正确命令。完整命令手册见 [SKILL.md](SKILL.md)。

## 安装

前置依赖：`ffmpeg`（Windows `winget install ffmpeg` / macOS `brew install ffmpeg` / Linux `apt install ffmpeg`）。

将本目录放置到以下任一位置（含 `SKILL.md` 与 `delogo.html`）：

| 助手 | 项目级 | 用户全局 |
|------|--------|---------|
| Claude Code | `./.claude/skills/ffmpeg-skill/` | `~/.claude/skills/ffmpeg-skill/` |
| Codex | `./.codex/skills/ffmpeg-skill/` | `~/.codex/skills/ffmpeg-skill/` |
| pi | `./.pi/skills/ffmpeg-skill/` | `~/.agents/skills/ffmpeg-skill/` |

安装后重启对应助手使 skill 生效。

## 去水印工具 `delogo.html`

浏览器打开，上传视频截图 → 鼠标框选水印区域 → 自动生成 `delogo=x=..:y=..:w=..:h=..` 参数，发给 AI 即可。

## 仓库结构

```
ffmpeg-skill/
├── SKILL.md       # 核心技能文件（命令手册，20 章）
├── delogo.html    # 去水印参数可视化提取工具
└── samples/       # 本地测试素材（不入库）
```
