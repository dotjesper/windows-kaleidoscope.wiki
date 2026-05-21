
Welcome to the **Windows kaleidoscope** wiki.

![Windows kaleidoscope](./.assets/github-repo-card-windows-kaleidoscope.png "Windows kaleidoscope")

This wiki is a companion to the [Windows kaleidoscope](https://github.com/dotjesper/windows-kaleidoscope/) repository - Windows kaleidoscope hosts and shares detection and remediation scripts, pre-built compliance policies, custom compliance discovery scripts, and supporting tools for managing Windows 10/11 devices with [Microsoft Intune](https://learn.microsoft.com/mem/intune/fundamentals/what-is-intune "What is Microsoft Intune"). The solution is designed to be modular and extensible, allowing you to pick and choose the components that best fit your needs.

For a full overview of the project, see the [README](https://github.com/dotjesper/windows-kaleidoscope).

## Getting started

Getting started with Windows kaleidoscope involves three steps.

1. Download the [latest release](https://github.com/dotjesper/windows-kaleidoscope/releases/latest) or clone the [repository](https://github.com/dotjesper/windows-kaleidoscope)
2. Review the solution area that matches your needs - each folder in the repository includes a `README.md` with details about the available packages and scripts
3. Test and validate locally before deploying to Microsoft Intune - see [[Testing and validation]] for guidance

## Solution areas

Windows kaleidoscope is organized into five solution areas, each covering a different aspect of Microsoft Intune device management.

| Solution area | Description |
|:--------------|:------------|
| Compliance policies | Pre-built Microsoft Intune compliance policy exports covering security settings, Microsoft Defender integration, and Windows version baselines |
| Custom compliance packages | PowerShell discovery scripts paired with `settings.json` rule definitions for custom compliance scenarios |
| Remediations | Detection and remediation script packages organized by purpose - `collect-*` for data collection, `monitor-*` for ongoing monitoring, and `invoke-*` for one-time actions |
| Platform scripts | One-time execution scripts for scenarios such as Windows Autopilot device preparation |
| Supporting scripts | Utility and reporting scripts for administrative tasks such as Microsoft Graph-based remediation reporting |

Each solution area has its own `README.md` in the repository with details about the available packages, naming conventions, and deployment settings.

## Design: parameters in scripts

All scripts in this repository use PowerShell parameters with sensible default values. This is a deliberate design choice - Microsoft Intune remediation scripts and platform scripts do not support passing parameters at runtime. However, parameters serve a critical purpose in the development and validation workflow.

When you test a script locally, you can override the defaults to validate different scenarios:

```powershell
# Test battery health detection with a custom threshold
.\detect.ps1 -batteryHealthThreshold 50

# Test device preparation with a custom prefix and naming method
.\device-preparation.ps1 -Prefix "PC" -NamingMethod "%SERIAL%"

# Simulate a failure in the sample script
.\detect.ps1 -DoTest 1 -DoFail $true
```

When the script runs in Microsoft Intune, it executes with the default values defined in the `param()` block. Once you have tested with different parameter values and found the configuration that fits your environment, update the default values in the script before uploading it to Microsoft Intune - the defaults become the production configuration.

For more details on validating scripts before deployment, see [[Testing and validation]].

## Requirements

Windows kaleidoscope is tested and validated on the following:

- Windows 11 24H2 Pro or Enterprise 64-bit (or newer)
- PowerShell 5.1
- Microsoft Intune with the Microsoft Intune Management Extension
- All scripts are compatible with [PowerShell Constrained Language Mode](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_language_modes "PowerShell Language Modes") (CLM)

Remediation scripts require users of the devices to hold one of the following licenses:

- Windows 10/11 Enterprise E3 or E5 (included in Microsoft 365 F3, E3, or E5)
- Windows 10/11 Education A3 or A5 (included in Microsoft 365 A3 or A5)
- Windows 10/11 Virtual Desktop Access (VDA) per user

## Quick links

Key resources for getting the most out of Windows kaleidoscope:

- [[Testing and validation]] - How to test and validate scripts before deploying to Microsoft Intune
- [[Deploying to Microsoft Intune]] - How to create script packages, assign, and monitor in the admin center
- [[Supporting scripts]] - Invoke-RemediationReport with examples, parameters, and troubleshooting
- [README](https://github.com/dotjesper/windows-kaleidoscope) - Project overview and full documentation
- [Contributing Guide](https://github.com/dotjesper/windows-kaleidoscope/blob/main/CONTRIBUTING.md) - How to get involved
- [Issues](https://github.com/dotjesper/windows-kaleidoscope/issues) - Report bugs or request features
- [Discussions](https://github.com/dotjesper/windows-kaleidoscope/discussions) - Questions, ideas, and conversations

---

*Page revised: May 20, 2026*

[![Jesper on Bluesky](https://img.shields.io/badge/follow-@dotjesper.bsky.social-whitesmoke?style=social&logo=bluesky)](https://bsky.app/profile/dotjesper.bsky.social/ "Follow Jesper")
[![Jesper on X](https://img.shields.io/badge/follow-@dotjesper-whitesmoke?style=social&logo=x)](https://x.com/dotjesper/ "Follow Jesper")
[![dotjesper.com](https://img.shields.io/badge/explore-dotjesper.com-whitesmoke?style=social&logo=rss)](https://dotjesper.com/ "Explore https://dotjesper.com/")
