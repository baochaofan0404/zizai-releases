# Windows 安装、更新与回退

[返回首页](../README.md) · [官方发行记录](https://github.com/baochaofan0404/zizai-releases/releases)

## 选择版本

首次使用优先选择稳定版。带 `Pre-release` 标记的版本用于自愿试用，可能有兼容性问题。没有对应的发行附件时，请等待发布，不要从 Issue、网盘或不明镜像下载。

在发行页 **Assets** 中找 Windows x64 的程序 ZIP 和同名 `.zip.sha256`。不要选 GitHub 自动生成的 `Source code`，它不包含程序。

## 校验下载

将两个文件放到同一个空目录，保留原文件名。在该目录打开 PowerShell，执行：

```powershell
$files = @(Get-ChildItem -File -Filter '*.zip')
if ($files.Count -ne 1) { throw '请在此目录只放一个程序 ZIP 和它的校验文件。' }
$zip = $files[0].FullName
$line = (Get-Content -LiteralPath "$zip.sha256" -Raw -ErrorAction Stop).Trim()
$hash = (Get-FileHash -LiteralPath $zip -Algorithm SHA256 -ErrorAction Stop).Hash
if ($line -notmatch '^([a-fA-F0-9]{64})\s+\*?(.+)$' -or $Matches[2] -ne $files[0].Name -or $Matches[1] -ne $hash) {
    throw '文件名或校验值不匹配，请勿运行。'
}
"一致，请再与发行页核对 SHA-256：$hash"
```

SHA-256 用来发现下载损坏，不能替代发布者签名。如果来源、签名或系统警告有疑问，请先停止，不要关闭系统防护。

## 首次运行

1. 将完整程序包解压到一个只有你或管理员能修改的新目录。不要在压缩包里直接运行，也不要覆盖旧安装。
2. 如已设置 `ZIZAI_HOME`，先确认它不会指向旧数据。桌面启动 `Zizai.exe` 前请阅读[权限说明](../SECURITY.md)。终端入口为 `zz.exe --help`。
3. 在「设置 → 模型与 API Key」配置自己的服务商、模型和密钥。先用不含私密数据的测试目录，保留写入和命令审批。

## 更新或退回

1. 查看目标版本说明，确认迁移要求。等待任务结束，从托盘退出桌面程序并退出使用同一数据目录的命令行实例。
2. 在本地备份旧程序、实际数据目录和外部工作项目。数据目录按 `--home`、`ZIZAI_HOME`、程序目录的顺序确定。备份可能含密钥和对话，务必保密。
3. 核对新 ZIP，解压到新目录，先用独立空数据目录试运行。需要旧记录时在数据副本上验证兼容性，不要让两个版本同时写入同一目录。
4. 如需回退，完全退出新程序，保留新增数据，使用旧程序和对应的未修改数据副本。回退程序不会撤销对外部项目文件的修改。

遇到问题？[提交已脱敏的复现步骤](https://github.com/baochaofan0404/zizai-releases/issues/new/choose)。
