<p align="center"><img src="assets/polaris-icon.png" width="72" alt="Polaris"></p>
<h1 align="center">Polaris</h1>
<p align="center">在 Mac 桌面上继续项目，把成果交给下一个 Agent。</p>
<p align="center"><a href="https://github.com/Arika1415/Polaris-Releases/releases/download/v1.17.17/Polaris-1.17.17-120-arm64-release.dmg"><img src="assets/download-macos.svg" width="258" alt="下载 Apple Silicon 版 Polaris"></a></p>
<p align="center">1.17.17 公开预览版 · Apple Silicon · macOS 13 或更高版本</p>
<p align="center"><a href="docs/GETTING_STARTED.zh-CN.md">使用指南</a> · <a href="https://github.com/Arika1415/Polaris-Releases/releases/tag/v1.17.17">更新说明与 SHA-256</a></p>

如果你用 Codex 改代码、让 DeepSeek Harness（DSH）复核结果，最费事的往往是重新解释项目进展。Polaris 把对话、执行过程和成果文件放在同一个项目里。一个 Agent 就能开始工作，也可以让两个 Agent 各自执行任务。

![点开悬浮球、输入草稿，收起再展开后草稿仍在](assets/polaris-expand.gif?v=workspace-draft)

[播放完整演示（MP4）](assets/polaris-expand.mp4?v=workspace-draft)

## 第一次使用

1. 在 Mac 上安装并配置 **Codex 或 DeepSeek Harness**。账号和可选模型由对应 Agent 提供。
2. 下载 DMG，把 **Polaris.app** 拖入「应用程序」后打开。跟随首次部署引导检查环境并选择 Agent。
3. 点开悬浮球，选择项目目录，在发送键旁选择模型并发送任务。下次打开同一个项目，就能继续查看对话与执行记录。

Apple Silicon 的 macOS 13 已有实机通过反馈。当前安装包采用 ad-hoc 签名，尚未完成 Apple 公证，首次启动可能受到 Gatekeeper 限制。Intel Mac 与 Windows 暂无已验收的公开安装包。

## 让另一个 Agent 接着做

例如，Codex 已经改完一段代码，你希望 DSH 在另一个项目中复核。打开接棒后，先查看并修改交接摘要，选好接收项目，再勾选要带走的成果文件。Polaris 复制并校验这些文件。接收方核对现状、你确认接管后，来源项目才归档，之后仍能追溯。归档保留工作记录，完整目录备份需要另行保存。

![审阅交接包、选择接收 Agent 与成果文件，再确认接管](assets/polaris-handoff-files.gif)

## 回到自己的工作节奏

| 你正在做什么 | 在 Polaris 里怎么做 |
|---|---|
| 等待长任务 | 收起面板继续用其他应用。拖动悬浮球靠近屏幕边缘，边条闪烁后松手贴边，点击即可恢复。 |
| 回看很早的决定 | 分页翻阅历史，新回复到达时保留阅读位置；点「回到最新」继续对话。需要大段阅读时进入黑底专注模式。 |
| 检查设计稿或图示 | 点击聊天缩略图放大、缩放或平移，拖动预览标题移动窗口。本地 HTML 图示可直接交互。图片生成取决于 Agent 能力，DSH 的附件支持仍有限制。 |
| 给不同项目定规矩 | 在规则管理里确认项目目标、人设和要求，聊天记录保留当次使用的规则版本。 |

[悬浮球贴边演示](assets/polaris-drag.mp4) · [聊天图片演示](assets/polaris-chat-images.mp4) · [接棒高清视频](assets/polaris-handoff-files.mp4)。演示使用 Polaris 原生界面、模拟桌面与示例任务。[查看素材来源](assets/README.md)。

## 数据与更新

聊天历史、规则和保存的图片位于本机。Polaris 不把项目内容上传到 Polaris 自有服务器。发给 Agent 的内容由你选择的 Agent 和服务商按其配置处理。

已有用户可通过「… → 更新与版本…」从 GitHub 下载并校验新版，保存任务后正常退出重开。1.10.43 及更早版本需手动安装一次。本仓库提供安装包、演示和指南，应用源码保存在私有仓库。

**English** · Polaris is a native Mac workspace for local Codex and DeepSeek Harness projects. Follow a running task from the desktop orb, review long conversations, and hand selected files to another agent. Install either agent first, then download the Apple Silicon DMG above.
