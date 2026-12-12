# PEProtect

PEProtect v1.4.4 提供 Windows PE 文件检查、发行签名与验签、授权签发，以及 Linux ELF 检查与基础加固。

**升级说明** 本版已移除沙箱识别、反调试、反分析和自保护运行时。Windows 端不再提供 EXE/DLL 打包、函数虚拟化、保护预设或已加固镜像的内部校验。检查功能不会执行目标文件。已有的独立发行签名仍可用发布者证书验证。

## 下载

在 [Releases](https://github.com/BaiLian3415/peprotect-release/releases/latest) 下载对应平台的文件。

| 平台 | 文件 |
| --- | --- |
| Windows x64 | `peprotect-windows-x64.exe` |
| Windows x86、ARM64 | `peprotect-inspect-windows-x86.zip`、`peprotect-inspect-windows-arm64.zip` |
| Linux x86-64、x86、ARM64、ARMv7 | `peprotect-inspect-linux-<架构>.tar.gz` |

## Windows x64

在 Windows Terminal 中打开程序。用方向键选择操作，Enter 打开，Esc 返回，按 L 切换中英文，Q 退出。设置环境变量 `NO_COLOR` 可关闭颜色。

- 在「转储镜像」按 Enter 选取文件，或按 Tab 输入路径，查看节、导入、导出、重定位、资源和证书表。
- 「查看 PE 信息」显示文件架构、入口点和镜像大小等摘要。
- 「生成发布者身份」生成加密 PFX 和公开 CER。「发行签名与验签」生成独立的 P7M 签名，验签时需要可信来源提供的 CER。
- 「授权」提供本机标识、密钥生成和授权签发。授权文件由使用它的应用负责验证。

## 跨平台检查器

解压后启动 `peprotect-inspect` 或 `peprotect-inspect.exe` 进入菜单。检查器支持 PE、ELF、Mach-O 和 ar 格式。Linux 下也可以用命令行检查 ELF 文件。

```sh
./peprotect-inspect -json ./libexample.so
./peprotect-inspect audit -check ./libexample.so
```

`harden` 将更改写入新 ELF 文件。Linux 软件包附带 `seal_delivery.py`，配合 Python 3 和 OpenSSL 3 使用。

## 校验下载

用 `SHA256SUMS.txt` 核对 Windows x64 程序，用 `SHA256SUMS-inspect.txt` 核对六个检查器压缩包。GitHub 发布证明关联发布仓库、标签及文件摘要。Windows x64 程序未附带 Authenticode 签名。

```powershell
Get-FileHash .\peprotect-windows-x64.exe -Algorithm SHA256
gh attestation verify .\peprotect-windows-x64.exe --repo BaiLian3415/peprotect-release --predicate-type https://github.com/BaiLian3415/peprotect-release/release-publication/v1 --signer-workflow BaiLian3415/peprotect-release/.github/workflows/publish.yml --source-ref refs/tags/v1.4.4
```
