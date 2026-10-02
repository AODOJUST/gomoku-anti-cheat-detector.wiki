# 安装指南

## 前置要求

- Microsoft Edge 或 Google Chrome（Chromium 内核）
- Windows / macOS / Linux 均可

## 方式 A：海外 / 可直连 GitHub

1. 打开 [Releases](../../releases)，下载最新版 `gomoku-detector-vX.Y.Z.zip`
2. 解压到一个**不会删除**的文件夹，例如：
   - Windows: `D:\gomoku-detector\`
   - macOS: `~/Applications/gomoku-detector/`
3. 浏览器地址栏输入：
   - Edge: `edge://extensions/`
   - Chrome: `chrome://extensions/`
4. 打开右上角 **开发者模式**
5. 点 **加载已解压的扩展程序**，选择刚解压的文件夹
6. 打开 `https://www.gomoku.com/` 或 `https://papergames.io/` 观战页

## 方式 B：中国大陆 / 无法直连 GitHub

### 用镜像加速下载

把下载链接前缀换成镜像站，例如：

```
https://ghproxy.net/https://github.com/AODOJUST/gomoku-anti-cheat-detector/releases/latest
```

其他可用镜像（有时效，失效就搜 "github 加速下载"）：
- `https://gh-proxy.com/`
- `https://mirror.ghproxy.com/`

### 其他办法

- 用手机下载 zip，通过微信/QQ/数据线传到电脑
- 让已安装的朋友把扩展目录整个打包发给你

下载解压后，安装步骤同方式 A 的第 3–6 步。

## 加载后必做

1. 扩展图标右键 → **网站访问权限** → 选 **在所有网站上**（或至少允许 `www.gomoku.com` 和 `papergames.io`）
2. 打开对战/观战页，按 **Ctrl+Shift+R** 硬刷新
3. 右上角出现"检测器已启动"浮层即成功

## 自动更新

v0.5.2 起内置一键更新：发现新版本时浮层会提示，点"一键更新"自动下载 zip 并通知重载。
