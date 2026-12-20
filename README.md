# AIRIA

CHUNITHM 自制谱面的编辑器（Windows）。直接读写 C2S 谱面，编辑区旁边可以随时预览游玩画面。

本仓库只放安装包和问题反馈，不含源码。

## 下载和安装

1. 到 [Releases](https://github.com/GiftiaAIRA/AIRIA-Chart-Editor/releases) 下载最新版本里以 `Setup.exe` 结尾的文件。内测版标着「Pre-release」。
2. 需要 Windows 10 / 11（64 位）。安装程序会检查 .NET 10 Desktop Runtime（x64）和 Microsoft Edge WebView2，缺少时按提示安装。
   安装时运行库下载失败（例如网络不通）的话，先手动装这两个再运行安装包：[.NET 10 Desktop Runtime（Windows x64）](https://dotnet.microsoft.com/download/dotnet/10.0)、[WebView2 Evergreen 独立安装程序（x64）](https://developer.microsoft.com/microsoft-edge/webview2/)。
3. 安装包没有数字签名，Windows 提示「已保护你的电脑」时点「更多信息 → 仍要运行」。

有新版本时程序会提示，也可以在「帮助 → 检查更新」里手动检查，在程序里直接更新。正式版发布后，内测版会自动更新成正式版。

同一版本里的 `.nupkg` 和 `releases.*.json` 是程序自动更新用的，不用下载。

## 反馈问题

1. 在程序里点「帮助 → 反馈问题…」，保存反馈文件（运行日志、版本和系统信息，可以选择附上当前谱面）。
2. 到 [Issues](https://github.com/GiftiaAIRA/AIRIA-Chart-Editor/issues/new/choose) 选「问题反馈」，照表填写，把反馈文件和截图拖进附件框。

功能建议选「功能建议」。
