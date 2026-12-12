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

## 1. ProcessLasso 无更新版 · 2026-12-12

本地补丁构建：去掉联网更新检测，不查新版本、不弹更新提示；ProBalance、Game Mode、CPU 亲和、I/O 优先级等功能保持原样，不替换内核驱动、不安装服务。

- 下载：[ProcessLasso-NoUpdate-2026.12.12.zip](https://github.com/DG666-Create/gzq/releases/download/pl-noupdate-2026.12.12/ProcessLasso-NoUpdate-2026.12.12.zip)
- 大小：11,530,304 字节
- SHA256：`9EC945B8C0543E7297DC6E93271ED83A74D01B66E06FACE781EDCD21D2F1CBA9`
- 使用：解压后运行 `程序文件\ProcessLassoLauncher.exe`（免安装；包里 16 个 exe 已全部改好，共 36 个程序文件）
- 基线：Process Lasso 16.x（主程序 2026-12-12 构建，资源 DLL 2026-01-22 构建）
- 风险：文件哈希与原始签名不自洽，部分安全软件可能报「未知修改」，如被拦截把解压目录加入信任区
- 仓库内不再存二进制，正文与校验信息以本页为准

---

## 更新说明

### 2026-12-12 · ProcessLasso 无更新版

- **改动范围**：仅更新检查路径。主程序 `0xCC4AE` 处 `74` → `EB`（`je` → `jmp`），跳过定时更新检查主体。
- **地址清零**：主程序 `0x1CD4A0`（108 字节）清 `versioninfo.php` 查询地址、`0x1C4830`（118 字节）清 `attribs.txt` 属性地址、`0x1C8130` 清 `activate.bitsum.com/check.php`。
- **其余组件**：15 个 exe 共清零 9 处更新/下载 URL —— `QuickUpgrade.exe`（`pl4sfx.exe` 下载器 ×2、`attribs.txt`）、`ProcessGovernor.exe`、`Insights.exe`、`InstallHelper.exe`、`TweakScheduler.exe`、`plActivate.exe`、`testlasso.exe`、`vistammsc.exe`。
- **编码处理**：所有 URL 均为 UTF-16LE，原地填 0、长度不变，PE 结构完好；手工「更新 → 立即检查」走的 `/updatecheck` 路径随 `check.php` 一起堵死。
- **未改动**：授权/试用逻辑、ProBalance 调节、Game Mode、CPU 亲和、I/O 优先级、电源方案、启动项。
- **主程序 SHA256**：`F24210F231D4D95619CB1A7AAF7BB82CD66851C680282E54E238E6E975E8BDF2`
- **回滚**：原版仍在 `D:\Program Files\Process Lasso\`（内含 `.plbak` 补丁前备份），另有一份 `D:\PL_NoUpdate\`。
- **校验方式**：

```powershell
Get-FileHash .\ProcessLasso-NoUpdate-2026.12.12.zip -Algorithm SHA256
# 期望：9EC945B8C0543E7297DC6E93271ED83A74D01B66E06FACE781EDCD21D2F1CBA9
```

---

本包只供本地测试与学习使用，下载即表示已阅读并接受上述免责声明。
