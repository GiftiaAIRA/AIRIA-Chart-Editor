# AIRIA

CHUNITHM 自制谱面的编辑器，有 Windows 版和安卓版（手机、平板）。直接读写 C2S 谱面，编辑时可以随时预览游玩画面。

本仓库只放安装包和问题反馈，不含源码。

## 下载和安装

### Windows

1. 到 [Releases](https://github.com/GiftiaAIRA/AIRIA-Chart-Editor/releases) 下载最新版本里以 `Setup.exe` 结尾的文件。内测版标着「Pre-release」。
2. 需要 Windows 10 / 11（64 位）。安装程序会检查 .NET 10 Desktop Runtime（x64）和 Microsoft Edge WebView2，缺少时按提示安装。
   安装时运行库下载失败（例如网络不通）的话，先手动装这两个再运行安装包：[.NET 10 Desktop Runtime（Windows x64）](https://dotnet.microsoft.com/download/dotnet/10.0)、[WebView2 Evergreen 独立安装程序（x64）](https://developer.microsoft.com/microsoft-edge/webview2/)。
3. 安装包没有数字签名，Windows 提示「已保护你的电脑」时点「更多信息 → 仍要运行」。

有新版本时程序会提示，也可以在「帮助 → 检查更新」里手动检查，在程序里直接更新。正式版发布后，内测版会自动更新成正式版。

同一版本里的 `.nupkg` 和 `releases.*.json` 是程序自动更新用的，不用下载。

### 安卓（内测）

1. 到[安卓版的发布页](https://github.com/GiftiaAIRA/AIRIA-Chart-Editor/releases/tag/android)下载以 `.apk` 结尾的文件，在手机或平板上点开安装。
2. 需要安卓 8.0 以上。系统提示「不允许安装未知来源的应用」时，按提示允许打开它的那个应用（例如浏览器）安装。
3. 打开后提示浏览器组件过旧的话，在应用商店更新「Android System WebView」和 Chrome。

有新版本时顶栏会出现「更新」按钮，也可以在菜单「帮助 → 检查更新」里手动检查。版本号和 Windows 版一致；导出游戏曲目、导出视频、制作角色、创建课题等功能只在 Windows 版里有。

同一页里的 `android.json` 是应用自动更新用的，不用下载。

## 反馈问题

- **Windows 版**：在程序里点「帮助 → 反馈问题…」，保存反馈文件（运行日志、版本和系统信息，可以选择附上当前谱面）。再到 [Issues](https://github.com/GiftiaAIRA/AIRIA-Chart-Editor/issues/new/choose) 选「问题反馈」，照表填写，把反馈文件和截图拖进附件框。
- **安卓版**：没有反馈文件。直接到 [Issues](https://github.com/GiftiaAIRA/AIRIA-Chart-Editor/issues/new/choose) 选「问题反馈」，照表填写，另外写明手机或平板的型号、安卓版本，附上截图。

功能建议选「功能建议」。
