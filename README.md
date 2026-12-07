# 软件发布页

本仓库只做一件事：发布本地补丁构建的软件包。除下列这些包外，没有别的源码、配置或脚本。

## 免责声明

1. 本仓库所有软件包与说明仅供**个人学习、技术研究与逆向工程学习**使用，不得用于任何商业用途或二次分发牟利。
2. 请于下载后 **24 小时内**自行删除，并购买、使用官方正版软件。软件的著作权归原作者及原厂商所有，本仓库与任何官方主体无关。
3. 所有资源均按「现状」提供，不附带任何明示或默示担保，包括但不限于适销性、特定用途适用性与无侵权担保。
4. 下载、安装、运行本仓库任何文件所产生的**全部后果与风险由使用者自行承担**；因使用导致的系统故障、数据丢失、账号封禁、软件许可纠纷等，本仓库及发布者不承担任何责任。
5. 使用者应自行确认其行为符合所在地法律法规与软件许可协议；因违规使用产生的法律责任由使用者自负。
6. 若权利人认为本仓库内容侵犯其合法权益，请通过仓库 Issue 联系，核实后将于第一时间删除相关文件与链接。

> 下载即表示已阅读并接受上述全部条款。

---

## 1. ProcessLasso 17.0.2.20 · 补丁版

本地补丁构建，仅作用于授权 / 试用校验，ProBalance、Game Mode、CPU 亲和、I/O 优先级等功能保持原样，不替换内核驱动、不安装服务。

- 下载：[ProcessLasso-17.0.2.20-Patched.zip](https://github.com/DG666-Create/gzq/releases/download/plasso-17.0.2.20/ProcessLasso-17.0.2.20-Patched.zip)
- 大小：8,556,189 字节
- SHA256：`29244E4F4E6AFA6E23A0D05FE3F4A728F40DE39134A5892B3F0945FE5DD3C8DA`
- 安装：先卸载旧版，再解压覆盖安装目录
- 风险：文件哈希与原始签名不自洽，部分安全软件可能报「未知修改」

---

## 2. TreeSize Professional 9.9.1 · 永久专业版

内存态补丁构建，仅改目标进程内存映像中的判定点；磁盘上 `TreeSize.core.exe`、`LicenseManager.exe`、`TreeSizeContextMenu.dll` 逐字节不变（回归 R1 实测）。

- 下载：[TreeSizePro-9.9.1-Release.zip](https://github.com/DG666-Create/gzq/releases/download/treesizepro-9.9.1/TreeSizePro-9.9.1-Release.zip)
- 大小：114,325 字节
- SHA256：`10E0BCCE37234B7742E74A4AF336E79253A9118AECED837114E051B7E225EF61`
- 密钥：包内 `keys/` 仅含公钥；许可签名私钥不随包发布，本地自备 `keys/_private/`
- 使用：解压到任意目录 → `python tools/ts_patch.py probe` 只读体检 → `python tools/ts_regress.py` 跑 9 项回归 → `.\run.cmd` 一键自检
- 环境：Windows 10/11 x64、.NET Framework 4.8、Python 3.10+
- 风险：包内二进制未签名，可能出现「未知发布者 / 已修改」提示；内存补丁依赖启动器拉起，直接启动 `TreeSize.core.exe` 不生效

---

## 更新说明

### 2026-12-07 · TreeSize Professional 9.9.1 永久专业版

- **改动范围**：原生层 5 个站点（S1_ret0 `0x00F3D8A0`、S2_subarg `0x00F40320`、S3_nopjcc `0x00F40243`、S4_subptr `0x00F40264`、S5_force1 `0x00F39F1A`）+ 托管层 1 个站点（M1_gettype `0x000055AC`），全部等长补丁，不改代码尺寸；启动器另按授权 ID 定位许可容器并写入永久到期日（DPAPI CurrentUser 保护）。
- **未改动**：磁盘上的 `TreeSize.core.exe`、`LicenseManager.exe`、`TreeSizeContextMenu.dll` 逐字节不变；不含内核驱动、不安装服务、不改系统设置。
- **功能验证**：回归 9/9 PASS、功能实测 8/8 PASS、专业版导航面板 7/7 存在且 enabled；许可状态全局 @ `RVA 0x02EEEE70` 打补丁为 1 (Valid)，未打补丁对照组为 4 (Corrupted)。
- **已知问题**：二进制未签名，安全软件可能提示「未知发布者 / 已修改」，属预期现象；升级到新版本后站点 RVA 需重新定位。
- **升级路径**：解压新包覆盖旧目录 → 重跑 `ts_patch.py probe` 确认站点命中 → `ts_regress.py` 全绿后再日常使用。
- **校验方式**：

```powershell
Get-FileHash .\TreeSizePro-9.9.1-Release.zip -Algorithm SHA256
# 期望：10E0BCCE37234B7742E74A4AF336E79253A9118AECED837114E051B7E225EF61
```
### 2026-12-07 · ProcessLasso 17.0.2.20 补丁版

- **改动范围**：仅本地校验分支——授权状态判定、试用到期判定两处跳转改写为恒真返回，程序其余逻辑与官方构建一致。
- **未改动**：ProBalance 的调节逻辑（用户态 `SetPriorityClass` / `SetThreadPriority` / `SetProcessInformation`），以及电源方案接入、启动项、自动更新联网逻辑；本包不含任何内核驱动或系统服务，ProBalance 不依赖驱动。
- **功能验证**：ProBalance 规则、Game Mode 自动切换、CPU 亲和持久化、I/O 优先级、进程规则导入导出，逐项实测可用。
- **已知问题**：文件哈希与官方数字签名不自洽，首次运行时部分安全软件会提示「文件已被修改」，属预期现象；如被拦截，把安装目录加入信任区即可。
- **升级路径**：卸载旧版 → 清空安装目录残留 → 解压本包覆盖 → 重新导入之前的进程规则与电源方案。
- **校验方式**：

```powershell
Get-FileHash .\ProcessLasso-17.0.2.20-Patched.zip -Algorithm SHA256
# 期望：29244E4F4E6AFA6E23A0D05FE3F4A728F40DE39134A5892B3F0945FE5DD3C8DA
```

---

本包只供本地测试与学习使用，下载即表示已阅读并接受上述免责声明。
