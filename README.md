# PEProtect

PEProtect v1.4.8 提供 Windows PE 文件检查、发行签名与验签、授权签发，以及 Linux ELF 检查与基础加固。

**本次更新** Linux 的交互式结果页也有了 Ultra 粒子进度条。白色和薄荷青色星点沿已填充部分移动，进度按报告中当前可见的末行计算，不代表任务完成度。菜单和表单支持中英文切换，并根据终端宽度调整布局。

**升级说明** 所有 Windows 版本的程序名统一为 `peprotect.exe`，所有 Linux 版本统一为 `peprotect`。升级时请更新快捷方式和脚本中的旧路径。不同架构请解压到不同目录，以免同名文件互相覆盖。检查功能不会执行目标文件。

## 下载

在 [Releases](https://github.com/BaiLian3415/peprotect-release/releases/latest) 下载对应平台的文件。

| 平台 | 文件 |
| --- | --- |
| Windows x64 | `peprotect.exe` |
| Windows x86、ARM64 | `peprotect-inspect-windows-x86.zip`、`peprotect-inspect-windows-arm64.zip` |
| Linux x86-64、x86、ARM64、ARMv7 | `peprotect-inspect-linux-<架构>.tar.gz` |

## Windows x64

在 Windows Terminal 中打开程序。用方向键选择操作，Enter 打开，Esc 返回，按 L 切换中英文，Q 退出。在结果页用方向键或 PgUp、PgDn 滚动，按 U 可开关 Ultra 粒子动效。设置环境变量 `NO_COLOR` 可关闭颜色和动画。

- 在「转储镜像」按 Enter 选取文件，或按 Tab 输入路径，查看节、导入、导出、重定位、资源和证书表。
- 「查看 PE 信息」显示文件架构、入口点和镜像大小等摘要。
- 「生成发布者身份」生成加密 PFX 和公开 CER。「发行签名与验签」生成独立的 P7M 签名，验签时需要可信来源提供的 CER。
- 「授权」提供本机标识、密钥生成和授权签发。授权文件由使用它的应用负责验证。

## 跨平台检查器

Windows x86、ARM64 解压后运行 `peprotect.exe`，Linux 解压后运行 `./peprotect` 进入菜单。检查器支持 PE、ELF、Mach-O 和 ar 格式。Linux 下也可以用命令行检查 ELF 文件。

### Linux 终端操作

在 UTF-8 交互终端中运行 `./peprotect`。在主菜单按 **L** 切换中英文，使用方向键和 Enter 进入操作，按 Esc 返回，按 Q 退出。也可用 `PEPROTECT_LANG=zh-CN ./peprotect` 指定界面语言。命令行参数和报告原文保持不变。

- 在结果页按 **U** 暂停或恢复 Ultra 动效，按 ↑ / ↓ 滚动，按 PgUp / PgDn 翻页。调整窗口大小后，行号和进度条会重新计算。
- 终端需至少 32 列、10 行。`NO_COLOR=1 ./peprotect` 使用静态进度条。普通命令、管道和 `TERM=dumb` 模式不播放动画。

### 跨平台命令

跨平台检查器可在 Windows 下签发含试用天数或运行次数限制的授权，校验和扣减这类授权需要 Linux。

```sh
./peprotect -json ./libexample.so
./peprotect audit -check ./libexample.so
```

`harden` 将更改写入新 ELF 文件。Linux 软件包附带 `seal_delivery.py`，配合 Python 3 和 OpenSSL 3 使用。

## 校验下载

用 `SHA256SUMS.txt` 核对 Windows x64 程序，用 `SHA256SUMS-inspect.txt` 核对六个检查器压缩包。GitHub 发布证明关联发布仓库、标签及文件摘要。Windows x64 程序未附带 Authenticode 签名。

```powershell
Get-FileHash .\peprotect.exe -Algorithm SHA256
gh attestation verify .\peprotect.exe --repo BaiLian3415/peprotect-release --predicate-type https://github.com/BaiLian3415/peprotect-release/release-publication/v1 --signer-workflow BaiLian3415/peprotect-release/.github/workflows/publish.yml --source-ref refs/tags/v1.4.8
```
