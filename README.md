<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="icon-light.png">
    <source media="(prefers-color-scheme: light)" srcset="icon-dark.png">
    <img src="icon-dark.png" width="72" height="72" alt="Tether">
  </picture>
</p>

<h1 align="center">Tether</h1>

<p align="center">原生 macOS 终端、SSH、SFTP 与轻量数据库工作台（SwiftUI + Rust）。</p>

![Tether 界面预览](screenshot.png)

## 安装

### Homebrew（推荐）

```bash
brew tap slove/tap
brew install --cask tether
```

升级：

```bash
brew upgrade --cask tether
```

### 手动下载

前往 [Releases](https://github.com/slove/tether/releases/latest) 下载最新 `.dmg`（macOS 13+），拖入 **应用程序**。

未经过 Apple 公证，首次打开如被拦截，放行一次即可：

```bash
xattr -cr /Applications/Tether.app
```

## 适合拿来干什么

- **本地与 SSH**：多标签、多开；本地终端和 SFTP 本地栏默认落在 `~`。
- **分屏与广播**：支持多窗格、分割线拖拽调比例（双击回均分）；广播输入按窗格单独开关，适配 Linux / Windows 常用指令差异。
- **数据库工作区**：支持 PostgreSQL、MySQL、SQLite、Redis；同一数据库在分屏里禁止重复打开，最近查询结果可复制 TSV 或导出 CSV。
- **SFTP 双栏**：本地 / 远端对照浏览，双击远端文本配置可直接编辑保存。
- **界面与语言**：明暗主题、无重阴影细描边、中英切换。

## Free 与 Tether Pro

| 能力 | Free | Tether Pro |
| :--- | :--- | :--- |
| 保存会话数 | 最多 3 个 | 无限制 |
| 本地终端与基础 SSH / SFTP | 支持 | 支持 |
| 多标签克隆多开 | — | 支持 |
| 多分屏与按窗格广播 | — | 支持 |
| 数据库工作区（PG / MySQL / SQLite / Redis） | — | 支持 |
| SFTP 远端文件在线编辑 | — | 支持 |
| 价格 | ¥0 | ¥68 / 年 · ¥168 买断 |

## 反馈问题

本仓库仅用于发布安装包与说明页。提 [Issues](https://github.com/slove/tether/issues) 时带上：

- macOS 版本与芯片（Apple Silicon / Intel）
- Tether 版本号
- 最小复现步骤（SSH / 数据库问题附脱敏报错）
