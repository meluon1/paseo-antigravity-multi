# Paseo Antigravity Multi

Paseo Antigravity Multi 是一款**专为 Paseo（`>=0.18.0`）设计**的插件（不适用于 T3 Code 或 Orca），Fork 自 [`robbin/paseo-antigravity`](https://github.com/robbin/paseo-antigravity)。它基于本机官方 `agy acp` CLI，提供多账号 `GEMINI_HOME` 隔离、应用内官方 OAuth 授权登录、各账号独立 `agy usage --json` 用量配额查询，以及进度提示、有界取消、进程组清理和字节级历史回放保护。

## 工作方式

新建 Agent 时可选择 **Paseo Antigravity Multi** 使用本机默认 `agy` 登录态，或在 **设置 → 插件 → Paseo Antigravity Multi** 中添加多个独立账号（注册为 `paseo-antigravity-multi-<id>`）。每个独立账号均通过 `agy acp --gemini-dir <profileDir>` 配合文件凭据存储隔离运行，不修改系统 Keychain 或真实 `$HOME`，同时自动软链共享 `~/.gemini` 下的全局 `GEMINI.md`、Skills 与 `mcp_config.json`。

不会自动迁移由 Paseo 内置 Antigravity Provider 创建的既有会话。模型选择、思考档位、斜杠命令、技能、工具审批与会话恢复均继续基于 Paseo ACP SDK 工作。Full access 模式为可选模式，默认不开启。

在活跃轮次中约 30 秒无进展时插入一条警告提示，不误杀长耗时前景工具或待审批工具；取消操作带 5 秒兜底时限，关闭时有界清理独立进程组，历史回放采用字节级完整帧等待；插件绝不会自动重发 prompt。

## 环境与要求

需要 macOS 或 Linux、Paseo `>=0.18.0`，以及已在守护进程所在主机安装的官方 `agy` CLI（`>=1.5.0`，推荐 `>=1.5.24` 以支持 `agy usage --json`）。

Provider 状态检查在共享的约 95 秒冷启动预算内校验 `agy` CLI 版本并完成 ACP 握手，且绝不泄露授权 URL。用量配额通过官方 `agy usage --json` 子命令查询（独立账号使用临时隔离 `HOME`），并内置 60 秒冷却防抖、并发去重与本地持久化缓存回退。

## 隐私与边界

Prompt、工具输出与用量查询全部通过本机未修改的官方 `agy` CLI 发送至 Google Antigravity 服务端。插件不搭建第三方 OAuth 代理、不抽取 Token 给非官方接口、不调用未公开内部 API，也不读取私有的原生会话 SQLite 数据库或原始记录。账号资格、速率限制与网络故障无法由插件绕过。
