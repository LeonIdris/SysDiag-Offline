# 系统修复 · 离线启动器

> **推荐使用 [火绒工具箱](https://github.com/LeonIdris/Huorong-Toolbox)**。如果你常用多款工具，下载一个 EXE 就能打开七款工具和修改 HOSTS 入口，还能同时运行不同工具。[直接下载工具箱（Windows x64，约 70.5 MB）](https://github.com/LeonIdris/Huorong-Toolbox/releases/latest/download/Huorong-Toolbox.exe) · [校验文件](https://github.com/LeonIdris/Huorong-Toolbox/releases/latest/download/SHA256.txt)
>
> 只需要本工具？下方仍提供独立版下载。

**[直接下载 SysDiag-Offline.exe（Windows x64，约 9.3 MB）](https://github.com/LeonIdris/SysDiag-Offline/releases/latest/download/SysDiag-Offline.exe)** · [校验文件](https://github.com/LeonIdris/SysDiag-Offline/releases/latest/download/SHA256.txt)

基于火绒个人版 6.0.13.6 原版组件。只需下载 EXE，无需安装火绒或 Sandboxie，GitHub 自动生成的 Source code 压缩包中不含可执行程序。

## 使用方法

非官方封装，需管理员权限，外层启动器未签名。请先核对 SHA-256，确认信任后再运行。

打开后会自动检查系统异常。请先查看检测结果，再决定是否修复，修改前建议备份重要数据。

## 已验证范围

在 Windows 11 x64 上连续两次启动并正常退出。已验证系统检测完成，未执行实际修复。

## 离线限制

启动器临时展开原版文件，使用 Windows 筛选平台限制该进程直接进行 IPv4 和 IPv6 通信，并限制子进程。建立限制失败时会停止启动。原版网络代码仍保留，限制不覆盖其他系统服务代发的请求。未安装火绒服务或驱动。


## 多开与升级

不同工具现在可以同时打开，同一工具仍限一个窗口。请先退出旧版，把需要同时使用的工具更新至 v1.1.0。文件粉碎 v1.0.0 可继续使用。

已在本机验证七个窗口同时响应、启动项管理关闭后重开，以及全部正常退出后的清理。请正常关闭窗口，最后退出的工具会清理共享临时目录和注册表路径。检测到不兼容的火绒配置时会停止启动，请保留原配置。

设置和记录可能保存在 %ProgramData%\LocalUtilityData\Shared-v11，旧版设置不会自动迁移。

## 核对 v1.1.0

在下载目录用 PowerShell 执行以下命令。

    Get-FileHash -LiteralPath '.\SysDiag-Offline.exe' -Algorithm SHA256

预期 SHA-256 为

    0E4C565A2ADE0ED79079FB55DF04004AE6DB7B4CD959FCDC6E74C3A5967F15A2

[版本记录](https://github.com/LeonIdris/SysDiag-Offline/releases/latest) · [反馈问题](https://github.com/LeonIdris/SysDiag-Offline/issues)

本项目与火绒官方无隶属关系。原版组件、规则和图标的权利归相应权利人所有。第三方许可见仓库中的 notices 目录。
