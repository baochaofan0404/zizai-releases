![自在 Zizai — Windows 桌面与命令行](assets/zizai.svg)

# 自在 Zizai

自在是一款 Windows AI 工作助手。选一个项目文件夹，让它读懂目录、拟一份修改计划，再由你决定哪些文件可以改、哪些命令可以运行。

**[查看发行记录](https://github.com/baochaofan0404/zizai-releases/releases)**　·　[安装与更新](docs/windows.md)　·　[反馈问题](https://github.com/baochaofan0404/zizai-releases/issues/new/choose)　·　[安全与隐私](SECURITY.md)

> **首个公开版正在准备中。** 目前没有公开安装包。点击仓库右上角 **Watch → Custom → Releases** 可订阅发布通知。这里是官方发行仓库，不包含应用源码，`Code → Download ZIP` 只会下载本站文档。

## 从一件小事开始

在一个测试文件夹里试试：

> 帮我梳理这个项目。先找入口、依赖和运行方法，告诉我依据是哪些文件。只读，不执行命令，也不改文件。

- **先看计划，再做决定。** 可以逐项审阅文件修改和命令申请。审阅时请检查目标路径、命令和权限。
- **不用守在窗口前。** 长任务可以在后台继续。如需暂停或停止，请用任务中心；关窗口不等于停止任务。
- **换一个入口继续。** 桌面用 `Zizai.exe`，终端用 `zz.exe`。切换前先退出正在使用同一数据目录的实例。

## 使用前请了解

Windows x64 · 桌面使用 Microsoft Edge · 模型服务及密钥由你提供 · 默认命令引擎需要 PowerShell 7。

桌面版请求管理员权限，**不是沙箱**。模型请求可能包含工作区文件、附件及命令输出，并可能产生服务商费用。第一次使用请保留审批，选择不含敏感资料的目录。

发现安全问题？请使用[私密报告](https://github.com/baochaofan0404/zizai-releases/security/advisories/new)，不要把密钥、配置文件或完整日志贴进公开 Issue。
