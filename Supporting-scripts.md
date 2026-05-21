Supporting scripts are utility and reporting scripts that complement the main solution. They help with common administrative tasks such as extracting, viewing, and exporting remediation data from Microsoft Intune.

> [!IMPORTANT]
> Do not run these scripts from PowerShell ISE.

Before using any supporting script, make sure you have the latest version of the repository and that you have installed any required dependencies.

## Invoke-RemediationReport.ps1

The `Invoke-RemediationReport.ps1` script connects to Microsoft Graph, fetches remediation package data, and exports device run state information to CSV or HTML. It is a working sample - a conceptual solution intended for inspiration and for extracting, viewing, and working with remediation data.

### Prerequisites

The script requires the following to run:

- PowerShell 5.1
- Microsoft Graph PowerShell module (`Microsoft.Graph`)
- Access to the Microsoft Graph API in your tenant with the following delegated permissions:
    - `Directory.Read.All` - required for reading organization metadata
    - `DeviceManagementConfiguration.Read.All` - required for reading remediation package data and device run states
- The user running the script must be able to consent to the requested permissions, or the permissions must be pre-consented by a tenant administrator
- The script does **not** require elevation - Microsoft Graph authentication handles permissions

### Parameters

The following parameters are available:

| Parameter | Type | Default | Description |
|:----------|:-----|:--------|:------------|
| `TenantId` | String | (default tenant) | Microsoft Entra ID tenant identifier for the Microsoft Graph connection |
| `ReportOutputType` | String | `csv` | Output file format - valid values are `csv` and `html` |
| `ReportOutputFolder` | String | Documents folder | Folder path where the report file is saved |
| `SelectOutputFolder` | Switch | - | Show a folder browser dialog to select the output folder interactively |
| `UseGridView` | Switch | - | Use Out-GridView for interactive package and row selection. Requires Windows PowerShell 5.1 with the `Microsoft.PowerShell.Utility` module and a desktop session - not available in PowerShell Core or non-interactive sessions. The script tests availability at runtime and falls back to console-based selection automatically if Out-GridView is not available. |
| `InstallRequiredComponents` | Switch | - | Install required PowerShell modules and package providers automatically |

### Examples

The following examples demonstrate common ways to run the script.

**Run with default settings (CSV output to Documents folder):**

```powershell
.\Invoke-RemediationReport.ps1
```

**Generate an HTML report and install required components:**

```powershell
.\Invoke-RemediationReport.ps1 -ReportOutputType "html" -InstallRequiredComponents
```

**Connect to a specific tenant with interactive package selection:**

```powershell
.\Invoke-RemediationReport.ps1 -TenantId "<TenantId>" -ReportOutputType "csv" -UseGridView
```

**Save the report to a custom folder using the folder browser:**

```powershell
.\Invoke-RemediationReport.ps1 -ReportOutputType "html" -SelectOutputFolder
```

**Full example with all options:**

```powershell
.\Invoke-RemediationReport.ps1 -TenantId "<TenantId>" -ReportOutputType "csv" -ReportOutputFolder "C:\Temp" -UseGridView -InstallRequiredComponents
```

### How the script works

The script follows a sequential workflow to collect and export remediation data.

1. **Module check** - The script checks if the required Microsoft Graph module is present. If the module is not found, it outputs a message and exits. Use `-InstallRequiredComponents` to install missing modules automatically.
2. **Connecting to Microsoft Graph** - The script authenticates with Microsoft Graph. If a `TenantId` is provided, it uses that for the connection. Otherwise, it connects using the default tenant. If the user cancels authentication, the script exits.
3. **Fetching organization metadata** - After a successful connection, the script fetches organization metadata from Microsoft Graph to identify the tenant.
4. **Reading remediation packages** - The script retrieves all remediation packages and their device run state data from the Microsoft Graph API.
5. **Interactive selection** - If `UseGridView` is specified and Out-GridView is available, the script opens the remediation details in a grid view for interactive selection. Otherwise, it uses a console-based numbered menu.
6. **Exporting results** - Selected rows are exported to either CSV or HTML, depending on the `-ReportOutputType` parameter. The file is saved to the specified output folder.

### Troubleshooting

Common issues and how to resolve them:

- **"Required module not found"** - Run the script with `-InstallRequiredComponents` to install the Microsoft Graph module automatically
- **Authentication cancelled** - The script exits gracefully. Re-run and complete the Microsoft Graph authentication prompt.
- **No remediation details found** - Verify that remediation script packages have been assigned and are active in your tenant
- **Out-GridView not available** - The script falls back to console-based selection automatically. Out-GridView is not available in PowerShell Core or in non-interactive sessions.

### Revision history

The revision history tracks changes to the `Invoke-RemediationReport.ps1` script.

| Version | Date | Changes |
|:--------|:-----|:--------|
| 1.0.0 | April 7, 2026 | Script rewrite, renamed parameters, new features, Windows 11 25H2 support |
| 0.9.4 | June 19, 2024 | Updated to support Windows 11 24H2, script improvements |
| 0.9.0 | June 19, 2024 | Updated to support Microsoft Graph, script improvements |
| 0.8.7 | October 24, 2023 | Updated to support Windows 11 23H2, minor bug fixes |
| 0.8.0 | September 4, 2023 | Conceptual preview |

## Related documentation

For more information about remediation reporting and Microsoft Graph, see the following resources:

- [Remediations](https://learn.microsoft.com/mem/intune/fundamentals/remediations/ "Remediations")
- [Microsoft Graph PowerShell overview](https://learn.microsoft.com/powershell/microsoftgraph/overview "Microsoft Graph PowerShell overview")

*Page revised: May 20, 2026*
