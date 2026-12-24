# Claude 安全助手

- [下载 Mac 版（Apple Silicon / Intel，v0.5.17）](https://github.com/markjizhi/claude-safe-client/releases/download/v0.5.17/ClaudeSafeClient-0.5.17-universal.dmg)
- [下载 Windows 版（x64，v0.5.17）](https://github.com/markjizhi/claude-safe-client/releases/download/v0.5.17/ClaudeSafeClient-0.5.17-x64.msi)
- [Mac 安装与使用指南](docs/install-manual.md)
- [Windows x64 安装与使用指南](docs/install-windows.md)

## Mac 可选附加工具

**必须先安装并配置好 Claude 安全助手，确认运行环境和代理正常，再安装断网保护。**

[打开断网保护实施方案，交给 Codex 安装](docs/guard-mac.md)

2.1 版新增定期 HTTPS 线路检测，同时限制容器出站和助手代理入口。仅在使用 ClashFX 的 Apple 芯片 Mac 上测试过。Windows 未测试，也没有提供 Windows 版断网保护。主要保护 Claude Code 所在容器，不能拦截 Chrome 或桌面客户端自身的所有直连。
