# 软件发布页

本仓库只做一件事：发布本地补丁构建的软件包。除下列这个包外，没有别的源码、配置或脚本。

## 免责声明

1. 本仓库所有软件包与说明仅供**个人学习、技术研究与逆向工程学习**使用，不得用于任何商业用途或二次分发牟利。
2. 请于下载后 **24 小时内**自行删除，并购买、使用官方正版软件。软件的著作权归原作者及原厂商所有，本仓库与任何官方主体无关。
3. 所有资源均按「现状」提供，不附带任何明示或默示担保，包括但不限于适销性、特定用途适用性与无侵权担保。
4. 下载、安装、运行本仓库任何文件所产生的**全部后果与风险由使用者自行承担**；因使用导致的系统故障、数据丢失、账号封禁、软件许可纠纷等，本仓库及发布者不承担任何责任。
5. 使用者应自行确认其行为符合所在地法律法规与软件许可协议；因违规使用产生的法律责任由使用者自负。
6. 若权利人认为本仓库内容侵犯其合法权益，请通过仓库 Issue 联系，核实后将于第一时间删除相关文件与链接。

> 下载即表示已阅读并接受上述全部条款。

---

## 1. Process Lasso 17.0.2.20 · 补丁版 · 2026-12-12

- 下载：[ProcessLasso-17.0.2.20-Patched.zip](https://github.com/DG666-Create/gzq/releases/download/plasso-17.0.2.20/ProcessLasso-17.0.2.20-Patched.zip)
- 大小：8,843,803 字节
- SHA256：`59543C94DB7839CB8415170AF74CC28111BFF5AD27B154ACBE32293648FF0746`
- 基线：Process Lasso 17.0.2.20（`ProductVersion` 实测 17.0.2.20），免安装整合包
- 启动：解压后运行 `ProcessLasso-17.0.2.20-Patched\程序文件\ProcessLassoLauncher.exe`
- 风险提示：本包为修改版，仅供个人离线使用；更新/激活相关联网地址已被清零，不建议用于生产环境。

### 更新说明 2026-12-12

基于 17.0.2.20 关闭联网更新检查，不查新版本、不弹更新提示，「更新 → 立即检查」也不再报版本。

| 位置 | 改动 |
|---|---|
| `ProcessLasso.exe 0xCC4AE` | `74` → `EB`（`je` → `jmp`），跳过定时更新检查主体 |
| `ProcessLasso.exe 0x1CD4A0`（108 B） | 清零 `versioninfo.php` 版本查询地址 |
| `ProcessLasso.exe 0x1C4830`（118 B） | 清零 `attribs.txt` 版本属性地址 |
| `ProcessLasso.exe 0x1C8130` | 清零 `activate.bitsum.com/check.php` |
| 其余 15 个组件 | 共 9 处更新/下载 URL 清零：`QuickUpgrade.exe`（`pl4sfx.exe` ×2、`attribs.txt`）、`ProcessGovernor.exe`、`Insights.exe`、`InstallHelper.exe`、`TweakScheduler.exe`、`plActivate.exe`、`testlasso.exe`、`vistammsc.exe` |

所有 URL 均为 UTF-16LE，**原地填 0、长度不变**，PE 结构完好；主程序 `0xCC4AE` 处读回 `EB-74`。
手动「立即检查」走 `pl-update.cmd` 的 `/updatecheck` 参数，随 REST 地址清零一并失效。

**未改动**：程序业务逻辑、许可与激活流程（`plActivate.exe` 除 URL 外）、`.plbak` 备份（未打进包内）。

主程序 `ProcessLasso.exe` SHA256：`F24210F2F231D4D95619CB1A7AAF7BB82CD66851C680282E54E238E6E975E8BDF2`

**回滚**：包内不含 `.plbak`，需要回滚请使用你自己的原始安装副本。
