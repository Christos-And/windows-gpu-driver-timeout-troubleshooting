# Windows 11 – AMD GPU Driver Timeout Investigation

## Project Overview

A real-world technical troubleshooting project investigating intermittent AMD Radeon GPU driver timeouts on a Windows 11 workstation.

The investigation uses kernel crash dump analysis, Windows diagnostic utilities, PowerShell, hardware monitoring and controlled configuration testing to identify the underlying cause without unnecessary system modifications.

**Project status:** Investigation in progress  
**Incident date:** 28 November 2026  
**Incident ID:** INC-001

## System Specifications

| Component | Specification |
|---|---|
| Operating System | Windows 11 |
| CPU | AMD Ryzen 7 9700X |
| GPU | AMD Radeon RX 7800 XT |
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

Windows Reliability Monitor identified the following event:

| Parameter | Result |
|---|---|
| Problem Event Name | LiveKernelEvent |
| Error Code | 141 |
| Category | Hardware Error |
| Dump Type | Live Kernel Dump |
| Incident Time | 23:30 |
| Crash Dump | WATCHDOG-20261128-2330.dmp |

Event Viewer was also examined for related display driver errors, hardware errors and resource exhaustion events.

No relevant errors were visible in the inspected System log interval.

## 4. Kernel Crash Dump Analysis

Microsoft WinDbg was installed using Windows Package Manager:

```powershell
winget install Microsoft.WinDbg
```

The crash dump was located in:

```text
C:\Windows\LiveKernelReports\WATCHDOG
```

The following WinDbg command was executed:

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

Relevant graphics scheduler functions included:

- VidSchiCheckHwProgress
- VidSchiResetEngines
- VidSchiResetHwEngine

The analysis identified the AMD kernel-mode graphics driver as the module associated with the GPU engine timeout.

This finding identifies the affected graphics subsystem but does not establish the underlying root cause or confirm physical GPU failure.

Additional driver module information was retrieved using:

```text
lmvm amdkmdag
```

## 5. Graphics Driver Investigation

Installed graphics drivers were retrieved using PowerShell:

```powershell
Get-CimInstance Win32_VideoController |
    Select-Object Name, DriverVersion, DriverDate
```

| Graphics Adapter | Driver Version |
|---|---|
| AMD Radeon RX 7800 XT | 32.0.31041.1004 |
| AMD Radeon Integrated Graphics | 32.0.21030.2001 |

Both graphics adapters were detected.

The RX 7800 XT was configured as the primary high-performance GPU.

## 6. Hardware Monitoring

AMD Adrenalin was used to inspect hardware temperatures, utilization, power consumption and tuning settings.

| Parameter | Observed Value |
|---|---|
| Dedicated GPU Temperature | 24°C |
| Integrated GPU Temperature | 35°C |
| CPU Temperature | 38.5°C |
| Dedicated GPU Power | 33 W |
| GPU Utilization | 5% |
| GPU Tuning | Default |
| CPU Tuning | Default |

No overheating was observed during idle monitoring.

No custom GPU overclocking, undervolting or VRAM overclocking was enabled in AMD Adrenalin.

Idle measurements do not establish hardware stability under load.

## 7. Memory and Paging File Investigation

Windows Task Manager was used to examine physical memory allocation, committed memory and operating memory frequency.

The Windows paging file was inspected using:

```powershell
Get-CimInstance Win32_PageFileUsage |
    Select-Object Name, AllocatedBaseSize,
    CurrentUsage, PeakUsage |
    Format-List
```

| Parameter | Result |
|---|---|
| Paging File Location | C:\pagefile.sys |
| Allocated Size | 1984 MB |
| Current Usage | 68 MB |
| Peak Usage | 77 MB |

No excessive paging was observed.

Memory usage at the exact time of the incident could not be established from these measurements.

## 8. BIOS Configuration and Controlled Testing

The UEFI BIOS was inspected to examine memory profiles, operating frequencies and voltage readings.

AMD EXPO was disabled as an isolated troubleshooting action.

| Parameter | Before | After |
|---|---|---|
| EXPO | Enabled | Disabled |
| Memory Speed | 6000 MT/s | 4800 MT/s |
| Memory Capacity | 32 GB | 32 GB |

The updated memory frequency was verified through Windows Task Manager.

The purpose of this configuration change is to investigate whether memory overclocking contributes to system instability.

## 9. Power Supply Voltage Inspection

Motherboard BIOS sensor readings were examined.

| Voltage Rail | Observed Value |
|---|---|
| 3.3 V | 3.376 V |
| 5 V | 5.080 V |
| 12 V | 12.216 V |

All observed readings were within standard ATX voltage tolerances.

These readings alone cannot establish power supply stability under load.

## 10. SSD Write Activity Investigation

Windows Resource Monitor was used to investigate potential excessive disk writes associated with AMD graphics software.

The following processes were examined:

- atieclxx.exe
- atiesrxx.exe
- RadeonSoftware.exe
- AMDRSServ.exe

No significant AMD-related disk activity was visible during the inspected monitoring intervals.

Most observed disk activity was associated with Windows services, browser session data and security software.

The existing graphics driver was retained to avoid introducing additional variables during the investigation.

## 11. Hardware-Accelerated GPU Scheduling

Windows graphics settings were inspected.

Hardware-Accelerated GPU Scheduling (HAGS) was found to be enabled.

This remains a potential troubleshooting target due to the previous history of graphics-related sleep and wake issues.

HAGS has not been disabled at this stage because the investigation follows a single-variable testing methodology.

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

The investigation follows a structured troubleshooting process:

1. Identify and document the incident.
2. Collect diagnostic evidence.
3. Analyse kernel crash dumps.
4. Identify affected drivers and subsystems.
5. Examine hardware operating conditions.
6. Identify potential contributing factors.
7. Change one configuration variable at a time.
8. Monitor system stability.
9. Document results before proceeding.

## 14. Current Testing Status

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
- [x] Investigate SSD write activity
- [x] Disable EXPO and verify memory speed
- [ ] Monitor stability with EXPO disabled
- [ ] Test HAGS if the issue recurs
- [ ] Investigate GPU power management if necessary
- [ ] Establish root cause
- [ ] Verify final resolution

## 15. Technical Skills Demonstrated

- Windows system diagnostics
- Kernel crash dump analysis
- Microsoft WinDbg
- PowerShell administration
- Graphics driver troubleshooting
- Hardware monitoring
- UEFI BIOS configuration
- Memory configuration and diagnostics
- Storage activity investigation
- Incident documentation
- Root cause investigation
- Controlled troubleshooting methodology

## 16. Supporting Evidence

Sanitized screenshots and diagnostic outputs will be added to the repository as supporting evidence.

Raw kernel crash dumps will not be published due to potential sensitive system information.

## Conclusion

The investigation successfully identified an AMD graphics engine timeout associated with amdkmdag.sys.

The underlying cause has not yet been confirmed.

Controlled stability testing is ongoing, with EXPO disabled and all other relevant graphics settings retained.

This document will be updated as additional diagnostic findings become available.

## References

- [Microsoft – VIDEO_ENGINE_TIMEOUT_DETECTED](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-0x141---video-engine-timeout-detected)
- [Microsoft – WinDbg](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/)
