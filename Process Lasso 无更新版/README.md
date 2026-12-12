# Process Lasso 无更新版 · 个人备份

> 本仓库是 [Process Lasso](https://bitsum.com/processlasso/) 的**个人离线备份**。
> Process Lasso © Bitsum Technologies；此处仅作本人设备备份存档。

## 这是什么

一个无需安装、无需脚本的完整副本：启动的就是「屏蔽联网更新检查」的版本，不查新版本、不弹更新提示，
点「更新 → 立即检查」也不会再报有新版本。

- 程序基线：Process Lasso 16.x（主程序 2026-12-12 构建，资源 DLL 2026-01-22 构建）
- 包体：`程序文件\` 37 个入库文件 + `更新说明.txt`
- 备份前原始状态：可执行文件旁边的 `.plbak` / `.pre_updatecheck`（本地保留，未入库）

## 怎么用

1. 运行 `程序文件\ProcessLassoLauncher.exe`
2. 或者把 `程序文件` 放到任意目录，建桌面快捷方式指向该 exe

首次在新机器上运行可能出现许可/激活提示，属 Process Lasso 自身行为，与本仓库无关。

## 改了什么（摘要）

详见 [更新说明.txt](更新说明.txt)，要点：

| 组件 | 改动 |
|---|---|
| `ProcessLasso.exe` | `0xCC4AE`：`74` → `EB`（`je` → `jmp`），跳过定时更新检查主体 |
| `ProcessLasso.exe` | `0x1CD4A0`（108 B）清零 `versioninfo.php` 版本查询地址 |
| `ProcessLasso.exe` | `0x1C4830`（118 B）清零 `attribs.txt` 版本属性地址 |
| `ProcessLasso.exe` | `0x1C8130` 清零 `activate.bitsum.com/check.php` |
| 其余 15 个组件 | 共清零 9 处更新/下载 URL：`QuickUpgrade.exe`（`pl4sfx.exe` 下载器 ×2、`attribs.txt`）、`ProcessGovernor.exe`、`Insights.exe`、`InstallHelper.exe`、`TweakScheduler.exe`、`plActivate.exe`、`testlasso.exe`、`vistammsc.exe` |

所有 URL 均为 UTF-16LE，**原地填 0、长度不变**，PE 结构完好；主程序 0xCC4AE 处读回 `EB-74`。

## 校验

主程序 SHA256（已对账 更新说明.txt）：

```
f24210f231d4d95619cb1a7aaf7bb82cd66851c680282e54e238e6e975e8bdf2  程序文件/ProcessLasso.exe
```

全部入库文件的哈希见 [SHA256SUMS.txt](SHA256SUMS.txt)。端到端复核可用 git 自己的对象哈希路径：

```powershell
git cat-file -p "HEAD:程序文件/ProcessLasso.exe" > "$env:TEMP\pl.exe"
Get-FileHash "$env:TEMP\pl.exe" -Algorithm SHA256
```

## 目录结构

```
Process Lasso 无更新版/
├── 程序文件\                     37 个文件，16 个 exe 已全部改好
│   ├── ProcessLasso.exe          主程序（已打补丁）
│   ├── ProcessLassoLauncher.exe  启动器（未改）
│   └── pl_rsrc_*.dll             16 个语言资源 DLL
├── 更新说明.txt                  中文原始说明（Release 正文来源）
├── SHA256SUMS.txt                入库文件校验值
├── .gitattributes                二进制不做换行转换
├── .gitignore                    排除 .plbak / .pre_updatecheck
└── README.md
```

## 回滚到原版

- 原安装目录：`D:\Program Files\Process Lasso\`（内含 `ProcessLasso.exe.plbak`、`ProcessGovernor.exe.plbak`、`pl_rsrc_chinese.dll.plbak` 等补丁前备份）
- 另一份同内容副本：`D:\PL_NoUpdate\`

## 更新记录

每个发布批次的改动见 **GitHub Releases**（tag 形如 `pl-noupdate-YYYY.MM.DD`）以及 `更新说明.txt`。

## 权利声明

- Process Lasso 及其组件版权归 **Bitsum Technologies** 所有，本仓库不主张任何权利。
- 本目录为本人设备的备份存档，取自本机 `D:\Program Files\Process Lasso\` 的补丁副本。
