# PEProtect

PEProtect 是一款 Windows 程序加固工具，支持 x86 和 x64 的 EXE、DLL。可以用预设加固文件，也可以手动选择要保护的函数。

## 下载

在 [Releases](https://github.com/BaiLian3415/peprotect-release/releases/latest) 下载 `peprotect.exe`。程序在 Windows x64 上运行，无需安装。

## 使用

在 Windows Terminal 中运行 `peprotect.exe`，在主菜单选择「加固镜像」（Protect an image），再选输入文件和输出路径。方向键移动，Enter 确认，Esc 返回。在主菜单按 `L` 切换中文和英文。

## 校验下载

在下载目录运行：

```powershell
Get-FileHash .\peprotect.exe -Algorithm SHA256
```

将输出的哈希值与同一发行版中的 `SHA256SUMS.txt` 对照。
