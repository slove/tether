# Tether

**简体中文** · [English](README.en.md)

**Tether — 极简的跨平台终端、SSH、SFTP 与数据库工作台。** 想连啥，直接输入，回车就连。

- 官网：https://slove.github.io/tether/
- 仓库：https://github.com/slove/tether
- 购买 Tether Pro 年度版：https://www.creem.io/product/prod_52tU9B1RcSe3A9kn06W0ms
- 购买 Tether Pro 终身版：https://www.creem.io/product/prod_6RtnNZGFulv5ljunpa8bYT

## 界面预览

| 亮色 | 暗色 |
|---|---|
| ![Linux 亮色](docs/screenshots/linux-light.png) | ![Linux 暗色](docs/screenshots/linux-dark.png) |

## 功能

- 直接输入连接：`ssh 用户@主机`、SFTP、数据库连接串、SQLite 路径、本地路径，输完回车打开，不必先分类建连接
- 本地终端、SSH（主机指纹 TOFU 校验、终端/文件/探测一条连接多路复用、心跳保活）、Mosh（UDP 状态同步、漫游/断线恢复，远端需 `mosh-server` + UDP 60000-61000 可达）、SFTP 文件浏览与传输
- 本地端口转发（`ssh -L`）：新建/编辑 SSH 时填规则（`[绑定地址:]本地端口:远程主机:远程端口`，多条以 `;` 分隔），连接时真启动、与终端共用同一条 SSH 连接，关标签/窗格自动停，启动成功/失败在终端内明示
- 认证四种：密钥 / 密码 / ssh-agent / 键盘交互 2FA（密钥或 Agent 后自动回退 2FA，支持公钥+OTP 双因素，SSH 终端与 SFTP 均弹窗输入）；新建连接可填跳板机（ProxyJump 语法，多跳逗号分隔）；直接输入支持 `~/.ssh/config` 别名（含 HostName/User/Port/IdentityFile/ProxyJump 展开）
- Windows：SFTP 上传/下载/远程文件在线编辑、数据库结果表格、密码存 Credential Manager、终端选区复制、右键「编辑」预填、分屏窗格填任意连接
- 数据库工作区：PostgreSQL / MySQL / SQLite，TLS 不降级，流式结果与行数截断
- 分屏与广播、标签、连接选择器、右键菜单（置顶 / 重命名 / 编辑 / 删除）
- 明暗主题与冷暖配色、中英双语、4K / 高 DPI 抗锯齿、程序员等宽字体（Cascadia Mono / JetBrains Mono / Fira Code / Ubuntu Mono 等）与中文对齐
- 状态栏：会话状态、延迟、CPU / 内存 / 磁盘
- 三端同一套界面与操作：macOS、Windows、Linux，共享 Rust core

## 免费版与 Tether Pro

免费版可保存最多 3 个会话，含本地终端与 SSH、基础 SFTP。Tether Pro 解锁无限会话与多标签克隆、多分屏与广播、数据库工作区、SFTP 远程文件在线编辑、Mosh 模式与端口转发。

购买后授权码由 Creem 发放到邮箱，在应用内「对比 / 升级」填入激活；年度版与终身版可选，价格见 Creem 商品页。授权走 Creem 官方接口验码，无需自建服务器。

## 下载

最新版 **v0.2.0**，到 [GitHub Releases](https://github.com/slove/tether/releases/tag/v0.2.0) 下载对应平台安装包：

- macOS：[Tether-macOS.dmg](https://github.com/slove/tether/releases/download/v0.2.0/Tether-macOS.dmg)（未公证，首次打开请右键点「打开」）
- Windows：[Tether-Windows.zip](https://github.com/slove/tether/releases/download/v0.2.0/Tether-Windows.zip)（未签名，SmartScreen 提示时点「更多信息 → 仍要运行」）
- Linux：[Tether-Linux.tar.gz](https://github.com/slove/tether/releases/download/v0.2.0/Tether-Linux.tar.gz)（需要 GTK ≥ 4.14）

## 授权说明

Tether 是闭源收费软件，源码暂不公开。本仓库只提供安装包与官网主页。免费版可保存最多 3 个会话；Tether Pro 年度版与终身版经 Creem 购买，授权码由 Creem 发放到邮箱，在应用内激活。
