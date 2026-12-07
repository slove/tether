# Tether

**原生、克制、高效率的 macOS 终端、SFTP 与数据库一体化工作台**  
*A native, minimalist macOS workspace for Terminal, SSH, SFTP & Databases.*

---

### 核心特性 / Highlights

- **原生 SwiftUI + Rust 双引擎**：告别 Electron 内存占用，原生流畅响应与 Rust 异步并发连接。
- **多分屏与跨系统同步广播**：支持多窗格并行操作，广播输入自动适配 Linux 与 Windows 指令差异。
- **SFTP 双栏传输与在线编辑**：左右双栏文件管理，支持双击远程配置文件直接编辑保存。
- **轻量数据库工作区**：原生集成 PostgreSQL、MySQL、SQLite 与 Redis 快速浏览与查询。
- **雾灰 / 暗黑极简视觉**：支持中英双语切换与多套无阴影极细描边主题配色。

---

### 安装与首次打开说明 / Installation

1. 前往右侧 **[Releases](https://github.com)** 下载最新 `Tether-0.1.0.dmg`（支持 macOS 13 / 14 / 15）。
2. 双击挂载镜像，将 **Tether** 拖入 **Applications（应用程序）** 文件夹。
3. **首次打开放行**：由于独立分发版本未经过 Apple 公证，如系统提示“无法验证开发者”，在终端执行以下命令后即可正常打开：
   ```bash
   xattr -cr /Applications/Tether.app
   ```

---

### 免费版与 Tether Pro 对比

| 功能权益 | 免费版 (Free) | Tether Pro |
| :--- | :---: | :---: |
| 保存会话数量 | 最多 3 个 | **无限制** |
| 本地终端与基础 SSH / SFTP | ✓ | **✓** |
| 多标签克隆多开 | — | **✓** |
| 多分屏与跨系统智能同步广播 | — | **✓** |
| 数据库工作区 (PG / MySQL / SQLite / Redis) | — | **✓** |
| SFTP 远程文件在线编辑 | — | **✓** |
| 价格（含未来 iPad / iPhone 通用版权益） | **¥0** | **¥68/年 · ¥168 终身买断** |
