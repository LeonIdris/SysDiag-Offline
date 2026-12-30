# 系统修复 · 离线启动器

**[直接下载 SysDiag-Offline.exe（Windows x64，约 9.3 MB）](https://github.com/LeonIdris/SysDiag-Offline/releases/latest/download/SysDiag-Offline.exe)** · [校验文件](https://github.com/LeonIdris/SysDiag-Offline/releases/latest/download/SHA256.txt)

基于火绒个人版 6.0.13.6 原版组件。只需下载 EXE，无需安装火绒或 Sandboxie，GitHub 自动生成的 Source code 压缩包中不含可执行程序。

## 使用方法

非官方封装，需管理员权限，外层启动器未签名。请先核对 SHA-256，确认信任后再运行。

打开后会自动检查系统异常。请先查看检测结果，再决定是否修复，修改前建议备份重要数据。

## 已验证范围

在 Windows 11 x64 上连续两次启动并正常退出。已验证系统检测完成，未执行实际修复。

## 离线限制

启动器临时展开原版文件，使用 Windows 筛选平台限制该进程直接进行 IPv4 和 IPv6 通信，并限制子进程。建立限制失败时会停止启动。原版网络代码仍保留，限制不覆盖其他系统服务代发的请求。未安装火绒服务或驱动。

一次只运行一个火绒工具。若检测到已有火绒配置，启动器会停止，请勿删除原有配置。正常退出会清理临时程序、临时注册表路径和网络限制。本机设置或记录可能保存在 %ProgramData%\LocalUtilityData\SysDiag 下。请勿分享这个目录。

## 核对 v1.0.0

在下载目录用 PowerShell 执行以下命令。

    Get-FileHash -LiteralPath '.\SysDiag-Offline.exe' -Algorithm SHA256

预期 SHA-256 为

    F3D15E413AC4A5BECD500A86EB688180BCAC1D14F8B08338022AEDF62F5F3AF2

[版本记录](https://github.com/LeonIdris/SysDiag-Offline/releases/latest) · [反馈问题](https://github.com/LeonIdris/SysDiag-Offline/issues)

本项目与火绒官方无隶属关系。原版组件、规则和图标的权利归相应权利人所有。第三方许可见仓库中的 notices 目录。
