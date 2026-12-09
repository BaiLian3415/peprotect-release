# PEProtect

PEProtect 提供 Windows EXE、DLL 加固，以及 Linux ELF 可执行文件和共享库的检查与基础加固。Windows 版支持 x86 和 x64 文件，可以使用预设，也可以手动选择要保护的函数。

## 下载

在 [Releases](https://github.com/BaiLian3415/peprotect-release/releases/latest) 选择适合你的文件。

- Windows x64 加固工具下载 `peprotect-windows-x64.exe`，无需安装。
- Windows x86 和 ARM64 分别下载 `peprotect-inspect-windows-x86.zip` 和 `peprotect-inspect-windows-arm64.zip`，用于检查可执行文件和库。
- Linux 下载与系统架构匹配的 `peprotect-inspect` 压缩包，提供 x86-64、x86、ARM64 和 ARMv7。

## 使用

在 Windows Terminal 中运行 `peprotect-windows-x64.exe`，在主菜单选择「加固镜像」（Protect an image），再选输入文件和输出路径。在主菜单按 `L` 可切换中英文。Windows 检查器解压后运行 `peprotect-inspect.exe`。

在 Linux 上解压后运行 `./peprotect-inspect` 打开全屏终端菜单。方向键选择，Enter 打开，Esc 返回，Q 退出。也可以直接检查 ELF 文件。

```sh
./peprotect-inspect -json ./libexample.so
./peprotect-inspect audit ./libexample.so
```

Linux 版也支持授权与发行签名的签发和校验。

Linux ARM64 和 ARMv7 已通过虚拟机回归测试。Windows ARM64 检查器已在 Windows PE ARM64 中验证启动和 PE 识别。

## 校验下载

用 `SHA256SUMS.txt` 核对 Windows x64 加固工具，用 `SHA256SUMS-inspect.txt` 核对 Windows 和 Linux 检查器压缩包。

```powershell
Get-FileHash .\peprotect-windows-x64.exe -Algorithm SHA256
```

从 v1.3.13 起，可用 GitHub CLI 验证发布文件的签名。下面以 Windows x64 文件为例，检查器压缩包也用同一条命令验证。

~~~powershell
gh attestation verify .\peprotect-windows-x64.exe --repo BaiLian3415/peprotect-release --predicate-type https://github.com/BaiLian3415/peprotect-release/release-publication/v1 --signer-workflow BaiLian3415/peprotect-release/.github/workflows/publish.yml
~~~
