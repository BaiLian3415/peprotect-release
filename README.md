# PEProtect

PEProtect 是一款 Windows 程序加固工具，支持 x86 和 x64 的 EXE、DLL。可以用预设加固文件，也可以手动选择要保护的函数。

## 下载

在 [Releases](https://github.com/BaiLian3415/peprotect-release/releases/latest) 选择适合你的文件。

- Windows x64 下载 `peprotect.exe`，无需安装。
- Linux 或 macOS 下载对应架构的 `peprotect-inspect` 压缩包。macOS 需要 13 或更新版本。

## 使用

在 Windows Terminal 中运行 `peprotect.exe`，在主菜单选择「加固镜像」（Protect an image），再选输入文件和输出路径。在主菜单按 `L` 可切换中英文。

Linux 和 macOS 解压后运行：

```sh
./peprotect-inspect ./程序或库
./peprotect-inspect -json ./libexample.so
```

检查器可以读取 ELF、Mach-O、PE 和 ar 归档，显示文件类型和架构。它只做文件检查，暂不加固 ELF 或 Mach-O。

## 校验下载

在下载目录中核对 SHA-256。Windows 使用 `SHA256SUMS.txt`，Linux 和 macOS 使用 `SHA256SUMS-inspect.txt`。

```powershell
Get-FileHash .\peprotect.exe -Algorithm SHA256
```
