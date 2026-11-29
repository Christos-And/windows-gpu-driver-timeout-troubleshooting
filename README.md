# Windows 11 – AMD GPU Driver Timeout Investigation

![Platform](https://img.shields.io/badge/Platform-Windows%2011-blue)
![GPU](https://img.shields.io/badge/GPU-Radeon%20RX%207800%20XT-red)
![Status](https://img.shields.io/badge/Status-Investigation%20In%20Progress-orange)

## Project Overview

A real-world IT troubleshooting project investigating intermittent AMD Radeon GPU driver timeouts on a Windows 11 workstation.

The investigation combines kernel crash dump analysis, Windows diagnostic utilities, PowerShell, hardware monitoring and controlled configuration testing.

The objective is to identify the underlying cause while avoiding unnecessary system modifications and maintaining workstation stability.

| Incident Information | Details |
|---|---|
| Incident ID | INC-001 |
| Incident Date | 28 November 2026 |
| Error | LiveKernelEvent 141 |
| Affected Subsystem | AMD Radeon Graphics |
| Investigation Status | In Progress |
| Root Cause | Not yet confirmed |
| Last Updated | 29 November 2026 |

## System Specifications

| Component | Specification |
|---|---|
| Operating System | Windows 11 |
| OS Build | 26200 |
| CPU | AMD Ryzen 7 9700X |
| Dedicated GPU | AMD Radeon RX 7800 XT |
| Integrated GPU | AMD Radeon Graphics |
| Motherboard | MSI MAG B650 Tomahawk |
| RAM | 32 GB DDR5-6000 |
| Power Supply | Thermaltake GF A3 750W |
| Virtualization | Microsoft Hyper-V |
| Graphics Driver | 32.0.31041.1004 |

## 1. Incident Description

An AMD Adrenalin driver timeout notification appeared while Hyper-V virtual machines were running and Adobe Photoshop was being launched.

Windows recovered without a complete system crash.

The workstation had previously experienced intermittent graphics-related issues during monitor sleep and wake transitions.

The application launch was treated as a possible trigger rather than an established root cause.

## 2. Diagnostic Tools

- Windows Reliability Monitor
- Windows Event Viewer
- Microsoft WinDbg
- Windows PowerShell
- Windows Package Manager (winget)
- Windows Task Manager
- Windows Resource Monitor
- AMD Adrenalin
- MSI UEFI BIOS

## 3. Initial Investigation

### Windows Reliability Monitor

Reliability Monitor identified the following hardware-related event:

| Parameter | Result |
|---|---|
| Problem Event Name | LiveKernelEvent |
| Error Code | 141 |
| Category | Hardware Error |
| Incident Time | 23:30 |
| Crash Dump | WATCHDOG-20261128-2330.dmp |

![Reliability Monitor](screenshots/01-reliability-monitor.png)

*Figure 1 — LiveKernelEvent 141 recorded by Windows Reliability Monitor.*

### Windows Event Viewer

The Windows System event log was inspected for relevant display driver errors, hardware errors and resource exhaustion events.

No related critical errors or warnings were visible in the inspected interval.

[View Event Viewer evidence](screenshots/02-event-viewer.png)

### Crash Dump Identification

The corresponding live kernel dump was located in:

```text
C:\Windows\LiveKernelReports\WATCHDOG
```

[View crash dump identification](screenshots/03-watchdog-dump.png)

## 4. Kernel Crash Dump Analysis

### WinDbg Installation

Microsoft WinDbg was installed using Windows Package Manager:

```powershell
winget install Microsoft.WinDbg
```

[View successful installation](screenshots/04-windbg-installation.png)

The WATCHDOG dump was opened in WinDbg.

[View loaded kernel dump](screenshots/05-windbg-dump-loaded.png)

### Diagnostic Command

```text
!analyze -v
```

### Analysis Results

| Diagnostic Field | Result |
|---|---|
| Error Code | 0x141 |
| Error Description | VIDEO_ENGINE_TIMEOUT_DETECTED |
| Module Name | amdkmdag |
| Image Name | amdkmdag.sys |
| Failure Bucket | LKD_0x141_IMAGE_amdkmdag.sys |

![WinDbg Analysis](screenshots/06-windbg-analysis.png)

*Figure 2 — Kernel crash dump analysis identifying the AMD graphics driver.*

Relevant graphics scheduler functions included:

- VidSchiCheckHwProgress
- VidSchiResetEngines
- VidSchiResetHwEngine

The analysis established that Windows detected an unresponsive graphics engine and initiated a recovery operation.

The AMD kernel-mode graphics driver was identified as the affected module.

This does not independently establish whether the underlying cause is software-related or hardware-related.

### Driver Module Inspection

Additional module information was requested using:

```text
lmvm amdkmdag
```

[View driver module information](screenshots/07-windbg-driver-module.png)

The limited contents of the mini kernel dump prevented direct identification of the complete driver version.

## 5. Graphics Driver Investigation

Installed graphics driver information was retrieved using PowerShell:

```powershell
Get-CimInstance Win32_VideoController |
    Select-Object Name, DriverVersion, DriverDate
```

| Graphics Adapter | Driver Version | Driver Date |
|---|---|---|
| AMD Radeon RX 7800 XT | 32.0.31041.1004 | 17 August 2026 |
| AMD Radeon Integrated Graphics | 32.0.21030.2001 | 25 September 2025 |

Both graphics adapters were detected by Windows.

The RX 7800 XT was identified as the primary high-performance GPU.

Different driver versions were recorded as a potential investigation variable, not as a confirmed fault.

## 6. GPU Tuning and Hardware Monitoring

AMD Adrenalin was inspected to identify custom tuning configurations.

![AMD Adrenalin Tuning](screenshots/08-adrenalin-tuning.png)

*Figure 3 — Default CPU and GPU tuning configuration.*

No custom GPU overclocking, undervolting or VRAM overclocking was enabled in AMD Adrenalin.

### Hardware Metrics

| Parameter | Observed Value |
|---|---|
| Dedicated GPU Temperature | 24°C |
| Integrated GPU Temperature | 35°C |
| CPU Temperature | 38.5°C |
| Dedicated GPU Power | 33 W |
| Dedicated GPU Utilization | 5% |
| Integrated GPU Utilization | 0% |
| CPU Utilization | 7% |

![Hardware Metrics](screenshots/09-hardware-metrics.png)

*Figure 4 — CPU and GPU operating conditions during idle monitoring.*

No overheating was observed during the inspection.

Idle measurements cannot establish thermal or electrical stability under load.

## 7. Memory and Paging File Investigation

Windows Task Manager was used to inspect memory capacity, operating frequency and committed memory.

![Initial Memory Configuration](screenshots/10-memory-before-expo.png)

*Figure 5 — Initial memory configuration operating at 6000 MT/s.*

The Windows paging file was inspected using:

```powershell
Get-CimInstance Win32_PageFileUsage |
    Select-Object Name, AllocatedBaseSize,
    CurrentUsage, PeakUsage |
    Format-List
```

### Paging File Results

| Parameter | Result |
|---|---|
| Paging File Location | C:\pagefile.sys |
| Allocated Size | 1984 MB |
| Current Usage | 68 MB |
| Peak Usage | 77 MB |

No excessive paging was observed.

Memory utilization at the exact time of the incident could not be established from the collected measurements.

The existing paging file configuration was retained.

## 8. UEFI BIOS Investigation

The MSI UEFI BIOS was inspected to examine memory profiles, operating frequencies and voltage readings.

### Memory Configuration

AMD EXPO was disabled as an isolated troubleshooting action.

![BIOS Memory Configuration](screenshots/11-bios-memory-settings.png)

*Figure 6 — EXPO disabled and adjusted DRAM speed set to 4800 MT/s before saving the configuration.*

### Voltage Inspection

Memory and CPU voltage readings were also inspected.

[View BIOS memory voltage readings](screenshots/12-bios-memory-voltages.png)

No manual voltage adjustments were performed.

### Power Supply Voltage Readings

| Voltage Rail | Observed Value |
|---|---|
| 3.3 V | 3.376 V |
| 5 V | 5.080 V |
| 12 V | 12.216 V |

![BIOS Power Supply Readings](screenshots/13-bios-psu-voltages.png)

*Figure 7 — Motherboard-reported power supply voltage readings.*

All observed readings were within standard ATX voltage tolerances.

Motherboard sensor readings alone cannot establish power supply stability under load.

## 9. Controlled Memory Configuration Test

After saving the BIOS configuration and restarting Windows, the updated memory speed was verified through Task Manager.

| Parameter | Before | After |
|---|---|---|
| EXPO | Enabled | Disabled |
| Memory Speed | 6000 MT/s | 4800 MT/s |
| Memory Capacity | 32 GB | 32 GB |

![Updated Memory Configuration](screenshots/14-memory-after-expo.png)

*Figure 8 — Memory operating at 4800 MT/s after disabling EXPO.*

The purpose of this test is to investigate whether memory overclocking contributes to the observed graphics instability.

All other relevant graphics settings were retained to isolate this variable.

## 10. Hardware-Accelerated GPU Scheduling

Windows advanced graphics settings were inspected.

Hardware-Accelerated GPU Scheduling (HAGS) was found to be enabled.

![Windows HAGS Configuration](screenshots/15-windows-hags-settings.png)

*Figure 9 — Hardware-Accelerated GPU Scheduling enabled in Windows.*

GPU scheduling and power-state transitions remain potential investigation targets due to the previous history of graphics-related sleep and wake issues.

HAGS has not been disabled because the current investigation follows a single-variable testing methodology.

Disabling HAGS will be considered if the issue recurs during memory configuration testing.

## 11. SSD Write Activity Investigation

Windows Resource Monitor was used to investigate potential excessive disk writes associated with AMD graphics software.

The following AMD-related processes were considered:

- atieclxx.exe
- atiesrxx.exe
- RadeonSoftware.exe
- AMDRSServ.exe

![Resource Monitor](screenshots/16-resource-monitor.png)

*Figure 10 — Initial process-level disk activity inspection.*

Detailed file-level disk activity was subsequently examined.

![Detailed Disk Activity](screenshots/17-resource-monitor-details.png)

*Figure 11 — File-level disk write activity inspection.*

Most observed disk activity was associated with:

- Windows notification databases
- Browser session data
- Security software
- Windows filesystem activity
- Background Windows services

No significant AMD-related disk activity was visible during the inspected intervals.

These observations do not rule out intermittent or indirect disk writes.

The existing AMD graphics driver was retained to avoid introducing additional variables.

## 12. Potential Root Causes

| Potential Cause | Investigation Status |
|---|---|
| AMD Graphics Driver Instability | Under investigation |
| GPU Power-State Transitions | Under investigation |
| Hardware-Accelerated GPU Scheduling | Pending testing |
| Memory Overclocking / EXPO | Currently testing |
| Dual Graphics Adapter Interaction | Unconfirmed |
| GPU Overheating | No evidence at idle |
| Excessive Paging | No evidence observed |
| Power Supply Instability | Unconfirmed |
| Physical GPU Failure | Unconfirmed |

## 13. Troubleshooting Methodology

The investigation follows a structured technical troubleshooting process:

1. Identify and document the incident.
2. Collect diagnostic evidence.
3. Analyse kernel crash dumps.
4. Identify affected drivers and subsystems.
5. Examine hardware operating conditions.
6. Identify potential contributing factors.
7. Change one configuration variable at a time.
8. Monitor system stability.
9. Document results before proceeding.
10. Verify the eventual resolution.

This approach minimizes unnecessary system changes and reduces the risk of introducing additional problems.

## 14. Investigation Timeline

| Date | Activity | Result |
|---|---|---|
| 28 November 2026 | GPU driver timeout | Windows recovered |
| 28 November 2026 | Reliability Monitor inspection | LiveKernelEvent 141 identified |
| 28 November 2026 | WinDbg installation | Completed |
| 28–29 November 2026 | Kernel crash dump analysis | amdkmdag.sys identified |
| 29 November 2026 | Graphics driver inspection | Driver versions recorded |
| 29 November 2026 | Hardware and memory monitoring | Baseline established |
| 29 November 2026 | BIOS configuration inspection | EXPO disabled |
| 29 November 2026 | Windows memory verification | 4800 MT/s confirmed |
| 29 November 2026 | HAGS inspection | Enabled; unchanged |
| 29 November 2026 | SSD write activity investigation | No suspicious AMD activity observed |
| Ongoing | Controlled stability testing | In progress |

## 15. Current Testing Status

- [x] Identify LiveKernelEvent 141
- [x] Investigate Windows Event Viewer
- [x] Install Microsoft WinDbg
- [x] Analyse the kernel crash dump
- [x] Identify the affected AMD graphics driver
- [x] Retrieve installed driver versions
- [x] Inspect hardware temperatures
- [x] Inspect GPU tuning configuration
- [x] Examine memory and paging file usage
- [x] Inspect BIOS voltage readings
- [x] Disable EXPO and verify memory speed
- [x] Inspect Windows GPU scheduling settings
- [x] Investigate SSD write activity
- [x] Document supporting evidence
- [ ] Monitor stability with EXPO disabled
- [ ] Test HAGS if the issue recurs
- [ ] Investigate GPU power management if necessary
- [ ] Establish root cause
- [ ] Verify final resolution

## 16. Technical Skills Demonstrated

- Windows system diagnostics
- Kernel crash dump analysis
- Microsoft WinDbg
- Windows PowerShell
- Windows Package Manager
- Graphics driver troubleshooting
- Hardware monitoring
- UEFI BIOS configuration
- Memory configuration and diagnostics
- Storage activity investigation
- Technical incident documentation
- Root cause investigation
- Controlled troubleshooting methodology

## 17. Supporting Evidence and Privacy

All 17 diagnostic screenshots are available in the [screenshots directory](screenshots/).

Screenshots have been reviewed and sanitized to reduce the exposure of private system information.

Raw kernel crash dumps are excluded from the public repository because they may contain sensitive information.

## Conclusion

The investigation identified an AMD graphics engine timeout associated with the amdkmdag.sys kernel-mode graphics driver.

The underlying root cause has not yet been confirmed.

Controlled stability testing is currently ongoing with EXPO disabled, while the original AMD graphics driver and Windows GPU scheduling configuration remain unchanged.

Future troubleshooting actions and findings will be documented as the investigation progresses.

## References

- [Microsoft — VIDEO_ENGINE_TIMEOUT_DETECTED](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-0x141---video-engine-timeout-detected)
- [Microsoft — WinDbg](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/)
- [Microsoft — Windows Debugger Commands](https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/)
