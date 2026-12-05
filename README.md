# PEProtect

PEProtect 提供 Windows EXE、DLL 加固，以及 Linux ELF 可执行文件和共享库的检查与基础加固。Windows 版支持 x86 和 x64 文件，可以使用预设，也可以手动选择要保护的函数。

## 下载

在 [Releases](https://github.com/BaiLian3415/peprotect-release/releases/latest) 选择适合你的文件。

- Windows x64 下载 `peprotect.exe`，无需安装。
- Linux 下载 x86-64 或 ARM64 的 `peprotect-inspect` 压缩包。

## 使用

在 Windows Terminal 中运行 `peprotect.exe`，在主菜单选择「加固镜像」（Protect an image），再选输入文件和输出路径。在主菜单按 `L` 可切换中英文。

在 Linux 上解压后运行 `./peprotect-inspect` 打开终端菜单。也可以直接检查 ELF 文件。

```sh
./peprotect-inspect -json ./libexample.so
./peprotect-inspect audit ./libexample.so
```

Linux 版也支持授权与发行签名的签发和校验。

## 校验下载

在下载目录中核对 SHA-256。Windows 使用 `SHA256SUMS.txt`，Linux 使用 `SHA256SUMS-inspect.txt`。

```powershell
Get-FileHash .\peprotect.exe -Algorithm SHA256
```
