# 2026-12-07 睡眠后整机异常诊断汇总

## 结论

1. 睡眠和第一次唤醒本身正常。系统于 `03:18:48` 进入 Standby，于 `07:53:16` 由电源键唤醒。
2. 第一故障点是 `08:09:19` 后的系统卡死。`WATCHDOG-20261207-0840.dmp` 完整证明这是
   `VIDEO_ENGINE_TIMEOUT_DETECTED (0x141)`，责任模块为 `amdkmdag.sys`。
3. 重启困难期间，`09:50:00` 又出现 `VIDEO_MINIPORT_FAILED_LIVEDUMP (0x1B0)`：
   AMD 显示适配器 `Start device failed`，状态为 `0xC0000001`。
4. `09:50:02` 的 `0xEF CRITICAL_PROCESS_DIED` 有独立原因：
   `svchost.exe_Power` 在 `shcore.dll` 中因 `c0000006`
   (`STATUS_IN_PAGE_ERROR`) 终止。与此对应，NTFS 日志记录了 NVMe
   `HYV512X3Q(XT)` 的 `STATUS_DEVICE_DATA_ERROR`。
5. 追加供电、SMART、WHEA 和 PCIe 证据后，主因判断调整为：供电或平台瞬时异常可能
   造成在途 PCIe/存储读取失败，进而出现 `amdkmdag.sys` TDR、`shcore.dll` 页入失败
   和 `0xEF`。SSD 更像记录者，不是已经证实的故障源。
6. 显示引擎确实停止推进，因此 GPU 驱动栈或 GPU 硬件仍是下游故障点；但仅凭现有转储
   不能排除 GPU 自身硬件问题。WHEA 没有记录 PCIe/内存机器检查事件。
7. 当前 AMD 驱动文件可完整读取，Authenticode 状态为 `Valid`，但 RX 5700 XT 仍为
   Code 39，问题状态为 `C0000006`。这与存储页入失败相符。
8. 供电仍是首要嫌疑，但尚未坐实：玄武 500K 的准确 12V 输出未能从公开资料确认，
   且 SMART 的 24 次 Unsafe Shutdown 不能与当前 Windows 日志逐笔对齐。

## 时间线

| 本地时间 | 事件 | 来源/结果 |
| --- | --- | --- |
| 03:18:48 | 系统进入 Standby | Kernel-Power 42，Application API |
| 07:53:16 | 电源键唤醒成功 | Power-Troubleshooter: `Power Button` |
| 07:54:46 | 用户会话解锁，随后发生 Video Idle Timeout | Sleep Study Type 1 |
| 08:03-08:04 | Windows Update、Defender 更新、C 盘和 D 盘优化 | 系统仍在处理后台工作 |
| 08:09:19 | 日志认定的意外关机起点 | EventLog 6008 |
| 08:40:45 | 对卡死系统生成 live dump | `VIDEO_ENGINE_TIMEOUT_DETECTED (0x141)` |
| 09:45:19 | 下一次成功进入操作系统的启动 | 上一次关机成功状态为 false |
| 09:46:29 | 用户在开始菜单发起重启 | User32 1074 |
| 09:48:43 | 再次启动 | 上一次关机成功状态为 false |
| 09:50:00 | 生成 AMD 显示 miniport 失败 live dump | `VIDEO_MINIPORT_FAILED_LIVEDUMP (0x1B0)` |
| 09:50:02 | 系统异常终止 | EventLog 6008 |
| 09:55:35 | 最终成功启动 | 该会话持续至今 |
| 09:55:47 | `0xEF` WER 报告落盘 | minidump 已生成 |
| 09:56:02 | 启动修复卸载近期安装的驱动更新 | 原因为 `FaultyDriverUpdateInstalled` |

## 原始证据

### 睡眠/唤醒

`System` / `Microsoft-Windows-Kernel-Power` / Event ID 42 / RecordId 2180：

```text
系统正在进入睡眠状态。
睡眠原因: Application API
```

`System` / `Microsoft-Windows-Power-Troubleshooter` / Event ID 1 / RecordId 2188：

```text
睡眠时间: 2026-12-06T19:18:43.614249800Z
唤醒时间: 2026-12-06T23:53:16.211016000Z
唤醒源: Power Button
```

### 08:40 首发卡死

`WATCHDOG-20261207-0840.dmp` 的 WinDbg `!analyze -v`：

```text
VIDEO_ENGINE_TIMEOUT_DETECTED (141)
One of the display engines failed to respond in timely fashion.

Failure.Bucket
Value  : LKD_0x141_IMAGE_amdkmdag.sys

SYMBOL_NAME: amdkmdag+1e7e40
MODULE_NAME: amdkmdag
IMAGE_NAME: amdkmdag.sys
PROCESS_NAME: msedge.exe
```

转储调试时间：

```text
Debug session time: Mon Dec 7 08:40:45.587 2026 (UTC + 8:00)
System Uptime: 1 days 4:12:46.733
```

### 09:50 显示适配器启动失败

`WATCHDOG-20261207-0950.dmp` 的 WinDbg `!analyze -v`：

```text
VIDEO_MINIPORT_FAILED_LIVEDUMP (1b0)
Livedumps triggered by dxgkrnl when a miniport driver failed

Arg1: 0000000000000002, Start device failed
Arg2: ffffffffc0000001, NTSTATUS
```

### 09:50 的 0xEF

`System` / `Microsoft-Windows-Kernel-Power` / Event ID 41 / RecordId 2430：

```text
BugcheckCode = 239 (0xEF)
BugcheckParameter1 = 0xffff890ab0d3c0c0
BugcheckParameter2 = 0x0
BugcheckParameter3 = 0xffff890ab0d3c0c0
BugcheckParameter4 = 0x0
```

WinDbg minidump 分析：

```text
CRITICAL_PROCESS_DIED (ef)
CriticalProcessDied.Process: svchost.exe
PROCESS_NAME: svchost.exe
FAILURE_BUCKET_ID: 0xEF_svchost.exe_IMAGE_svchost.exe
```

对应 WER 报告：

```text
EventType=CriticalProcessFault2
NsAppName=svchost.exe_Power
ServiceGroupName=DcomLaunch
ServiceDllName=umpo.dll
IsFatal=1
Sig[3].Value=shcore.dll
Sig[6].Value=c0000006
```

### NVMe 读取错误

`Microsoft-Windows-Ntfs/Operational` / Event ID 148 / RecordId 568：

```text
读取失败，显示 STATUS_DEVICE_DATA_ERROR。
这可能指示磁盘出现故障。
文件名: ...\B417693\amdkmdag.sys
卷名: C:
设备型号: HYV512X3Q(XT)
总线类型: NVMe
```

`System` / `disk` / Event ID 7 / RecordId 2426：

```text
设备 \Device\Harddisk0\DR0 有一个不正确的区块。
```

### 当前 RX 5700 XT

`pnputil /enum-devices /class Display`：

```text
状态: 问题
问题代码: 39 (0x27) [CM_PROB_DRIVER_FAILED_LOAD]
问题状态: 0xC0000006
驱动程序名称: oem4.inf
```

当前驱动：

```text
Name: AMD Radeon RX 5700 XT
Status: Error
ConfigManagerErrorCode: 39
DriverVersion: 32.0.21025.1024
```

## 驱动安装与完整性

- `2026-12-05 11:41`: Windows Update 成功安装 AMD 驱动
  `32.0.21030.2001`，对应 DriverStore `u0420529.inf` 和内核服务
  `amduw23g-420529-5f0fe368`。
- `2026-12-05 15:04`: 服务 `amduw23g-420529-5f0fe368` 的启动类型从“按需启动”
  改为“已禁用”。
- `2026-12-05 15:10`: AMD 安装器从 `C:\AMD\AMD-Software-Installer` 安装
  `32.0.21025.1024`，对应 DriverStore `u0417878.inf` 和内核服务
  `amduw23g-417878-33000e3f`。
- 当前只保留 `u0417878.inf 32.0.21025.1024`。`u0420529.inf` 目录已不存在，
  `amduw23g-420529-5f0fe368` 服务也不存在。
- 当前 `amdkmdag.sys` 大小 `101637624` 字节。
- 当前 SHA-256：
  `CE10C1E2F1680FB292CFA1B0110EE97B7E17A7C261C19EA4ED75122140E40FBC`。
- Authenticode：`Valid`，`Signature verified.`，签名者为
  `Microsoft Windows Hardware Compatibility Publisher`。

启动修复关系：

- `2026-12-07 09:56:02` 启动修复记录：

```text
最近安装的驱动程序更新可能会阻止 Windows 启动。
修复操作: 卸载新安装的驱动程序更新
结果: 成功完成。错误代码 = 0x0
```

- WER 对应签名为 `FaultyDriverUpdateInstalled`。
- 但 `SrtTrail.txt` 和 WER 的 `Info` 字段为空，没有记录被卸载包的名称。
- 当前状态显示 Windows Update 的 `u0420529.inf 32.0.21030.2001` 及其服务已消失，
  只剩 AMD 安装器的 `u0417878.inf 32.0.21025.1024`。因此“启动修复移除了
  Windows Update 那套驱动”是高度吻合的推断，但现有官方日志没有直接写出包名，
  不能标成百分之百证实。

## 电源与存储检查

- Sleep Study 明确记录 `03:18:48` 到 `07:53:16` 的 Standby。
- `powercfg /energy` 完成，输出 18 个错误、20 个警告。
- 当前 S3 被 `Microsoft 基本显示驱动程序或 Microsoft 基本渲染驱动程序`临时禁用，
  这是 AMD 驱动未加载后的结果。
- `chkdsk C: /scan /perf`：

```text
Windows 已扫描文件系统并且没有发现问题。
无需采取进一步操作。
坏扇区          0 KB。
```

- `DISM /Online /Cleanup-Image /ScanHealth`：

```text
未检测到组件存储损坏。
操作成功完成。
```

- `sfc /verifyonly` 退出码为 `0`；CBS 日志最后阶段均为 `[SR] Verify complete`，
  未发现可引用的 manifest/corrupt 修复记录。

## 追加检查：WHEA

PowerShell：

```powershell
$start = [datetime]'2026-12-01T00:00:00'
$end   = [datetime]'2026-12-07T23:59:59'

Get-WinEvent -FilterHashtable @{
    LogName      = 'System'
    StartTime    = $start
    EndTime      = $end
    ProviderName = 'Microsoft-Windows-WHEA-Logger'
}

Get-WinEvent -FilterHashtable @{
    LogName   = 'System'
    StartTime = $start
    EndTime   = $end
    Id        = 17,18,19,47
}
```

结果：

- `Microsoft-Windows-WHEA-Logger` 在查询区间内没有事件。
- ID `17/18/19/47` 的全系统检索只命中启动、TPM、Windows Update 和 Wininit，
  不是 WHEA。
- 因此日志中没有 PCIe 链路纠错或内存机器检查记录。这不能证明这些硬件路径绝对正常，
  只说明当前没有 WHEA 证据。

## 追加检查：NVMe SMART

PowerShell：

```powershell
$smartctl = 'C:\Program Files\smartmontools\bin\smartctl.exe'
& $smartctl -a /dev/sda -d nvme
& $smartctl -j -a /dev/sda -d nvme
& $smartctl -l error /dev/sda -d nvme
```

原始结果：

```text
Model Number:                       HYV512X3Q(XT)
Firmware Version:                   GT540005
SMART overall-health self-assessment test result: PASSED

Critical Warning:                   0x00
Temperature:                        45 Celsius
Available Spare:                    91%
Available Spare Threshold:          1%
Percentage Used:                    0%
Power Cycles:                       42
Power On Hours:                     40
Unsafe Shutdowns:                   24
Media and Data Integrity Errors:    36
Error Information Log Entries:      0
Warning  Comp. Temperature Time:    0
Critical Comp. Temperature Time:    0
```

判断：

- `PASSED` 是固件根据临界警告给出的总体状态，不能覆盖非零媒体完整性错误。
- 只有 40 通电小时、42 次加电，却已有 36 次媒体/数据完整性错误和 24 次非安全关机，
  与该盘上多个不同文件的 `DEVICE_DATA_ERROR` 相互印证。
- `Available Spare = 91%`、`Percentage Used = 0%` 说明不是闪存磨损耗尽。
- 这些计数更像控制器、固件、供电或链路在特定条件下失稳，而不是正常寿命损耗。

## 追加检查：供电、PCIe 与关机计数

当前平台：

```text
CPU: AMD Ryzen 5 5600, 6C/12T
Mainboard: ASUS PRIME B550M-K ARGB
Memory: 2 x 8 GB JUHOR DDR4-3200
GPU: AMD Radeon RX 5700 XT, TBP 225 W
PSU: 玄武 500K, 500 W, 使用 2 年以内
```

Kernel-Power 41 全历史：

```text
2026-12-07 09:45:22  BugcheckCode=0
2026-12-07 09:48:46  BugcheckCode=0
2026-12-07 09:55:38  BugcheckCode=239 (0xEF)
COUNT=3
```

Kernel-Boot 20：

```text
TOTAL=14
FAILED=3
```

三处失败启动全部发生在 2026-12-07；System 日志从 2026-01-30 保留至今。
SMART 同时记录：

```text
Power Cycles=42
Unsafe Shutdowns=24
```

因此不能用 24 次 Unsafe Shutdown 直接推算“24 次系统崩溃”。需要做一次正常重启
前后的 SMART 差分，确认干净重启是否也会增加 Unsafe Shutdown。

重启后采集脚本已做过同会话试跑：由于 LastBootUpTime 未变化，结果为
`Power Cycles 42 -> 42`、`Unsafe Shutdowns 24 -> 24`，并正确标记为
`INCONCLUSIVE`。真实重启对照尚待执行。

StorPort/NVMe：

```text
Microsoft-Windows-StorPort/Operational: 不存在
stornvme System events: 0
System ID 11/129/153 的存储 provider 记录: 0
Kernel-PnP 219: 12 条，全部是设备/驱动加载失败
```

因此当前没有 StorPort 129、Stornvme 11/153 或 PCI Link reset 的直接证据。

Storage-ClassPnP XML 按设备拆分后：

```text
NVMe HYV512X3Q(XT), Event 502: 30
NVMe HYV512X3Q(XT), Event 505: 31
First: 2026-12-05 12:53:09
Last:  2026-12-07 09:56:24
Status: 0xC000009C
Sense Key: 3
ASC: 0x11
```

大部分早期 `507` 错误属于 SanDisk USB 和 General UDisk，不属于 NVMe。

WHEA 与 PCI：

```text
WHEA-Logger System events: 0
Kernel-WHEA/Errors warning/error events: 0
Kernel-WHEA/Operational warning/error events: 0
PCI Operational warning/error events: 0
```

当前 PCIe 链路：

```text
NVMe:  8.0 GT/s x4  | max 8.0 GT/s x4   (PCIe 3.0 x4)
GPU:  16.0 GT/s x16 | max 16.0 GT/s x16 (PCIe 4.0 x16)
```

当前链路没有降级，但不能恢复过去是否曾瞬时降级。

NVMe 温度：

```text
Temperature Sensor 1: 45 C
Temperature Sensor 2: 46 C
Warning Temperature Time: 0
Critical Temperature Time: 0
Telemetry Supported: false
```

该 NVMe 固件不支持 telemetry，因此历史温度峰值无法事后恢复。

08:03–08:09 负载时间线：

```text
08:03:29 Windows Update 开始下载
08:03:55 C: 重新剪裁/碎片整理完成
08:04:10 Defender 更新开始安装
08:04:16 Defender 更新安装完成
08:04:27 D: 移动硬盘碎片整理完成
08:09:19 日志认定的意外关机起点
08:40:45 生成 amdkmdag 0x141 TDR live dump
```

这段属于 CPU/存储高负载，不是 GPU 满载压力；与供电问题时间上吻合，但不能仅凭
5 分钟间隔坐实 PSU。

玄武 500K 公开资料：

- 未能找到能与该型号精确匹配的厂商页面、铭牌图或可信商品规格。
- 缺少 `+12V` 额定电流、联合功率和单/多路结构，无法计算真实 12V 余量。
- 当前平台满载连续功耗估算约 360–390 W；RX 5700 XT 瞬时峰值更高。
- 500 W 电源不等于必然不足，但 12V 能力与瞬态响应必须由实物铭牌确认。

## 仍未确定

- 08:40 的 TDR 已证明 AMD 显示引擎停止推进，但只能证明 GPU 栈是下游故障点。
  `amdkmdag.sys` 页面无法读取，支持“存储 IO 故障导致驱动代码页无法及时页入”的解释。
- NVMe SMART 已出现明确的媒体完整性错误，因此“显卡和 SSD 恰好各坏一次”的假设证据
  较弱；但目前仍不能证明 GPU 硬件完全正常。
- 没有 WHEA 事件，不能据此排除未记录的 PCIe、供电或内存错误。
- 启动修复没有写出被卸载驱动的包名，所以无法百分百证明它删除的就是
  `u0420529.inf`。
- 玄武 500K 的 12V 实际能力仍未确认；没有 HWiNFO 或万用表数据，无法验证电压跌落。
- SMART Unsafe Shutdown 的计数语义尚未通过一次正常重启差分验证。

## 收尾状态

- AMD RX 5700 XT 已恢复：设备状态正常、Code 39 已解除、当前
  `2560 x 1440 @ 180 Hz`。
- Windows 自动驱动搜索已关闭：`SearchOrderConfig=0`。
- 快速启动已关闭：`HiberbootEnabled=0`，无需重复修改。
- S3 已重新可用；休眠和混合睡眠尚未启用。
- 物理电源键 AC 动作已在项目收尾时由 `3`（关机）改为 `0`（不操作）；
  DC 值不存在，符合台式机配置。未启用休眠。
- `chkdsk /scan` 已在本次诊断中完成，文件系统未发现问题、坏扇区 0 KB，因此未重复执行。
- 临时健康基线脚本 `Check-DiskHealth.ps1` 和 `.scratch\health-log.txt`
  已在项目收尾时按用户确认送入回收站，不再保留。

## 诊断产物

- `reports/sleepstudy.html`
- `reports/energy.html`
- `logs/windbg-watchdog-0840-full.txt`
- `logs/windbg-watchdog-0840-small.txt`
- `logs/windbg-watchdog-0950-small.txt`
- `logs/windbg-minidump-0xef.txt`
- `logs/whea-logger-events.txt`
- `logs/smartctl-nvme-a.txt`
- `logs/smartctl-nvme-a.json`
- `logs/smartctl-nvme-error-log.txt`
- `logs/amd-driver-history-audit.txt`
- `logs/power-audit-20261207/kernel-power-41-all.txt`
- `logs/power-audit-20261207/kernel-boot-20-all.txt`
- `logs/power-audit-20261207/storage-classpnp-nvme-only.txt`
- `logs/power-audit-20261207/pcie-current-links.txt`
- `logs/power-audit-20261207/whea-pci-health.txt`
- `logs/power-audit-20261207/smart-counter-baseline.json`
- `logs/power-audit-20261207/smart-counter-post-reboot.json`
- `logs/power-audit-20261207/smart-counter-comparison.txt`
- `logs/power-audit-20261207/psu-model-research.txt`
- `logs/power-audit-20261207/Collect-PostRebootSMART.ps1`
- `raw/WER/ReportArchive/*/Report.wer`
- `raw/LiveKernelReports/WATCHDOG-20261207-0840.dmp`
- `raw/120726-11734-01.dmp`
