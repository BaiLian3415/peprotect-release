# PEProtect v1.2.1 正式版

PE 程序加固工具：把原生 x64 / x86 PE 程序（EXE 与 DLL）加固成只有字节码的形式，代码经自研虚拟机解释执行，配合反调试、加密与授权校验，提高逆向与二次打包的门槛。

本仓库提供 PEProtect 的 Windows 发行文件。源码在私有仓库 `peprotect-internal`。

## 发行文件

| 文件 | 说明 |
|---|---|
| `peprotect.exe` | Windows x64 单文件终端界面，已使用 PEProtect 自身引擎加固 |
| `SHA256SUMS.txt` | `peprotect.exe` 的 SHA256 校验和 |

## 快速上手

在支持虚拟终端序列的交互式 Windows 控制台中运行 `peprotect.exe`，即可打开全屏界面。方向键选择，Enter 确认，Esc 返回，主菜单按 Q 退出。文件字段按 Enter 打开 Windows 文件对话框，按 Tab 可输入或粘贴路径。

界面支持简体中文和英文，默认跟随 Windows 显示语言。主菜单按 `L` 可即时切换，也可设置 `PEPROTECT_LANG=zh-CN` 或 `PEPROTECT_LANG=en` 指定启动语言。设置 `NO_COLOR=1` 可关闭颜色。

- **Protect an image** 选择输入和输出文件，并可选预设或指定要虚拟化的函数。
- **Presets** 查看、导入和导出预设。
- **Dump an image** 查看 PE 信息。报告中的函数已逐个通过试转换，按 Enter 进入函数选择，按 A 全选、I 反选或空格切换当前项。
- **Describe a PE image** 查看加固镜像记录的保护配置。
- **Verify a protected image** 校验加固产物。主菜单还提供机器指纹、授权签发和引擎自检。

## 系统要求

- Windows x64 和支持虚拟终端序列的交互式控制台，例如 Windows Terminal。

## 验证状态

- 发行构建来自源码提交 `2f58c77aec5383bb8658bfee3d6e8edfeb2aa9af`，使用 Visual Studio 2026 在 Windows x64 本机验收。
- 全部 9 项 CTest 通过。自保护后的发行文件通过 Windows manifest、加固结构校验和 ConPTY 回归，覆盖中英文切换、无色模式、Unicode 路径、函数筛选与批量选择，以及加固和校验流程。
- 此构建关闭了依赖 Zydis 的可选详细反汇编功能。

## 已知限制

- 便携镜像的密钥携带是架构性问题（32 位种子明文在入口跳板中，ChaCha 密钥只靠种子异或）。
- `--vm-pages` 大镜像故障、DeepScan 名字黑名单尚未修复。
- 详见源码仓库 README 的“已知限制”一节。

## 版本

- v1.2.1（2026-12-03）：函数 Dump 只展示通过试转换的函数，可直接进入选择页。加入全选、反选和已选计数。
- v1.2.0（源码版本）：黑白灰 TUI、Windows 原生文件对话框、可选的 v2 字符串加密和扩展的启动完整性校验。

- v1.1.3（2026-12-02）：更新 TUI 的菜单分组、焦点和结果状态，支持简体中文和英文。窄窗口下按键提示可换行，报告可逐行滚动或翻页。
- v1.1.2（2026-12-02 构建更新）：增强预设的 x64 函数变异并加入原生 MBA；函数选择支持直接原生调用目标和相应的调用表回执。Release 验收包含 9/9 CTest，以及自保护镜像的 manifest 和 ConPTY 回归。此前 2026-12-01 的预设档位显示与 `Verify`/`Info` 入口边界修复也包含在内。
- v1.1.0 TUI 更新（2026-12-01）：发行程序直接启动终端界面，移除产品命令行子命令。自保护后的 Windows manifest 保持可读。

- v1.1.0（2026-11-30）：预设（low/medium/power/max，JSON 导入导出）、内置 dump、挑函数保护（--functions）、OpenCode 风格终端界面；ASLR 已完成（--aslr 可与 --encrypt-sections / --integrity 联用，仍不支持 --strip-relocs）。源码提交 `30dd970`，tag `v1.1.0`（CI 第 150 次全绿）。
  - 修复版二进制（2026-11-30 当晚，第二版）：首批 1.1.0 二进制自保护配方含环境拒绝开关，在开着 VBS / 内存完整性 / Hyper-V 的机器上会静默拒绝运行（无任何输出）。第一次修复（`2fdfd75`，只从配方里删掉开关）没有生效——`--level 3` / `--full` 会自动把这些开关重新打开；真正的修复（源码提交 `daf3e49`）是新增 `--no-deep-scan` / `--no-hook-check` 开关并在配方里用 `--no-anti-vm --no-deep-scan --no-hook-check --no-watchdog --no-watchdog-scan` 明确关掉，CI 收据确认四个开关均已关闭；同时新增 manifest 完整性检查，防止打包损坏导致加载器拒载。已下载旧二进制的请重新下载，SHA256 见 SHA256SUMS.txt。
- v1.0.0（2026-11-26）：首个正式版。源码提交 `4761402`（CI 第 95 次全绿）。
- v1.0.0 加固版（2026-11-27）：发行二进制已用自身引擎最强加固（CI 第 106 次全绿，自保护步骤通过，125 个函数虚拟化），替换未加固的版本；历史已清为单提交，不保留未加固二进制记录。

---
