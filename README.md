# PEProtect v1.1.0 正式版

PE 程序加固工具：把原生 x64 / x86 PE 程序（EXE 与 DLL）加固成只有字节码的形式，代码经自研虚拟机解释执行，配合反调试、加密与授权校验，提高逆向与二次打包的门槛。

本仓库是 v1.1.0 的发行仓库：只放发行文件，不放源码。源码在私有仓库 `peprotect-internal`。

## 发行文件

| 文件 | 说明 |
|---|---|
| `peprotect.exe` | 命令行工具本体（Windows x64，单文件，无运行时依赖）。发行版已用自身引擎最强加固（--full + extreme 预设），本体即加固产物 |
| `SHA256SUMS.txt` | peprotect.exe 的 SHA256 校验和 |

## 快速上手

```bat
peprotect vmp app.exe app_protected.exe --full   加固（虚拟化整个程序）
peprotect vmp app.exe app_protected.exe          加固（默认选项）
peprotect vmp app.exe app_protected.exe --preset max   用 max 预设加固
peprotect preset list                            查看内置预设
peprotect                                        打开终端界面（TUI）
peprotect dump app.exe                           查看 PE 与可虚拟化函数
peprotect verify app_protected.exe               校验
peprotect info app.exe                           查看 PE
peprotect hwid                                   本机指纹
peprotect vmtest                                 引擎自检
```

`peprotect vmp` 不带参数会打印完整选项表。也可以只虚拟化指定函数：`--virtualize-export` / `--virtualize-rva` / `--functions main,0x12e4`。

## 系统要求

- Windows x64（Server 2022 / VS 2022 构建并验证通过）
- 单个 EXE，静态链接，无运行时依赖，拷到哪都能用

## 验证状态

- GitHub Actions `windows-2022`（Server 2022，VS 2022）：CI 100% 全绿（8/8），--full 模式产物可正常运行。
- 尚未验证：VS 2026 预设路径、Win11 客户端上的实际行为。

## 已知限制

- 便携镜像的密钥携带是架构性问题（32 位种子明文在入口跳板中，ChaCha 密钥只靠种子异或）。
- `--vm-pages` 大镜像故障、DeepScan 名字黑名单尚未修复。
- 详见源码仓库 README 的“已知限制”一节。

## 版本

- v1.1.0（2026-11-30）：预设（low/medium/power/max，JSON 导入导出）、内置 dump、挑函数保护（--functions）、OpenCode 风格终端界面；ASLR 已完成（--aslr 可与 --encrypt-sections / --integrity 联用，仍不支持 --strip-relocs）。源码提交 `30dd970`，tag `v1.1.0`（CI 第 150 次全绿）。
  - 修复版二进制（2026-11-30 当晚，第二版）：首批 1.1.0 二进制自保护配方含环境拒绝开关，在开着 VBS / 内存完整性 / Hyper-V 的机器上会静默拒绝运行（无任何输出）。第一次修复（`2fdfd75`，只从配方里删掉开关）没有生效——`--level 3` / `--full` 会自动把这些开关重新打开；真正的修复（源码提交 `daf3e49`）是新增 `--no-deep-scan` / `--no-hook-check` 开关并在配方里用 `--no-anti-vm --no-deep-scan --no-hook-check --no-watchdog --no-watchdog-scan` 明确关掉，CI 收据确认四个开关均已关闭；同时新增 manifest 完整性检查，防止打包损坏导致加载器拒载。已下载旧二进制的请重新下载，SHA256 见 SHA256SUMS.txt。
- v1.0.0（2026-11-26）：首个正式版。源码提交 `4761402`（CI 第 95 次全绿）。
- v1.0.0 加固版（2026-11-27）：发行二进制已用自身引擎最强加固（CI 第 106 次全绿，自保护步骤通过，125 个函数虚拟化），替换未加固的版本；历史已清为单提交，不保留未加固二进制记录。
- 宣传视频已更新至 v5（2026-11-30）：1.1.0 抖音竖版，1080×1920，24 秒，Claude 风格，代码逐帧生成（tools/promo/douyin.py）。视频及生成脚本均不存入 git。

---
