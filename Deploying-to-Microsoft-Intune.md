This page covers how to create, assign, and monitor the different solution areas in the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431 "Microsoft Intune admin center"). Each solution area has a different deployment workflow - the sections below describe the steps for each.

## Remediation script packages

Remediation packages are the most common deployment type in this repository. Each package folder contains a `README.md` with the specific settings to use when creating the script package.

### Creating the script package

To create a remediation script package in Microsoft Intune, follow these steps:

1. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431 "Microsoft Intune admin center")
2. Navigate to Devices > Manage devices > Scripts and remediations
3. Select **Create** to create a new script package
4. Upload `detect.ps1` as the detection script
5. Upload `remediate.ps1` as the remediation script (if the package includes one - `collect-*` packages have detection only)
6. Configure the package settings according to the package `README.md`:
    - **Run this script using the logged-on credentials** - depends on the package
    - **Enforce script signature check** - depends on the package (see [[Testing and validation]] for script signing guidance)
    - **Run script in 64-bit PowerShell** - depends on the package

### Assigning and scheduling

Assign the script package to a device group and configure a schedule:

- **Daily** - recommended for `monitor-*` packages that should continuously enforce a desired state
- **Hourly** - for time-sensitive monitoring where faster detection is needed
- **Once** - for `invoke-*` packages that perform a one-time action

> [!CAUTION]
> Always assign to a pilot device group first. Expand to broader groups only after validating the results.

### Monitoring results

Review remediation output in the admin center:

1. Navigate to Devices > By platform > Windows > select a device
2. Select **Remediations** in the Monitor section

The admin center shows three output columns:

| Column | Source | What it shows |
|:-------|:-------|:-------------|
| Pre-remediation detection output | `detect.ps1` (first run) | Device state before remediation |
| Post-remediation detection output | `detect.ps1` (second run) | Device state after remediation |
| Error output | Both scripts | Error messages from `Write-Error` |

For bulk reporting across devices, see [[Supporting scripts]] for the `Invoke-RemediationReport.ps1` script.

Some scripts also write CMTrace-compatible log files to `%ProgramData%\Microsoft\IntuneManagementExtension\Logs\` on the device. Check the package `README.md` for the **External logging** field to see whether a script produces log files. These logs provide detailed execution traces beyond what the admin center output columns show and can be collected via Microsoft Intune device diagnostics.

For more information, see [Remediations](https://learn.microsoft.com/mem/intune/fundamentals/remediations/ "Remediations") on Microsoft Learn.

## Compliance policies

The compliance policy JSON files in the repository are Microsoft Graph API exports. They are not created manually - they are imported into Microsoft Intune using a management tool.

### Importing compliance policies

The recommended approach is to use the [IntuneManagement tool](https://github.com/Micke-K/IntuneManagement/ "IntuneManagement") for importing:

1. Download the policy JSON files from the `solution/compliance-policies/compliance-policies/` folder
2. Review the settings in each file to ensure they match your organization's requirements
3. Use IntuneManagement to import the JSON files into your tenant - the tool supports bulk import and can create missing groups during import
4. Assign the imported policies to a pilot device group

> [!CAUTION]
> - Never import compliance policies using automatic assignment
> - Never assign compliance policies outside your pilot group without validation
> - Always review and test policies before expanding assignment

### Recommendations

Two recommendations for managing compliance policies in your environment:

- **Use multiple focused policies** rather than combining many settings into a single policy. Each JSON file in this repository covers a single compliance area - this makes it easier to include, exclude, and troubleshoot individual policies.
- **Assign to devices, not users.** Compliance policies evaluate the device itself, regardless of who is using it. Assigning to devices ensures consistent standards.

For more information, see [Use compliance policies to set rules for devices you manage with Intune](https://learn.microsoft.com/mem/intune/protect/device-compliance-get-started "Use compliance policies to set rules for devices you manage with Intune") on Microsoft Learn.

## Custom compliance packages

Custom compliance packages extend standard compliance policies with custom detection logic. Deploying a package involves both a discovery script and a settings file.

### Creating the compliance policy

To deploy a custom compliance package in Microsoft Intune, follow these steps:

1. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431 "Microsoft Intune admin center")
2. Navigate to Devices > Windows > Compliance policies > Scripts
3. Upload the `discovery.ps1` script from the package folder
4. Create a new compliance policy and select **Custom Compliance** as the compliance type
5. Select the uploaded discovery script and upload the `settings.json` file from the same package folder
6. Assign the policy to a pilot device group

Non-compliant devices show the remediation strings defined in `settings.json`, including the actual detected value using the `{ActualValue}` placeholder.

For more information, see [Use custom compliance settings in Microsoft Intune](https://learn.microsoft.com/mem/intune/protect/compliance-use-custom-settings "Use custom compliance settings in Microsoft Intune") on Microsoft Learn.

## Platform scripts

Platform scripts run once on targeted devices and are typically used during enrollment or device setup.

### Creating the script policy

To deploy a platform script in Microsoft Intune, follow these steps:

1. Sign in to the [Microsoft Intune admin center](https://go.microsoft.com/fwlink/?linkid=2109431 "Microsoft Intune admin center")
2. Navigate to Devices > Manage devices > Scripts and remediations > Platform scripts
3. Add a new script and upload the `.ps1` file from the package folder
4. Configure the script settings according to the package `README.md`
5. Assign to a pilot device group

### Execution behavior

Platform scripts have specific execution behavior to be aware of:

- Scripts execute before Win32 apps during enrollment
- After successful execution, the script does not run again unless the script or policy changes
- If a script fails, Microsoft Intune retries three times for the next three consecutive check-ins
- Scripts time out after 30 minutes
- Microsoft Intune platform scripts do not support passing parameters at execution time

For more information, see [Use PowerShell scripts on Windows 10/11 devices in Microsoft Intune](https://learn.microsoft.com/mem/intune/apps/intune-management-extension "Use PowerShell scripts on Windows 10/11 devices in Microsoft Intune") on Microsoft Learn.

## Questions and issues

If you encounter issues during deployment or have questions about specific packages, use the following channels:

- [Discussions](https://github.com/dotjesper/windows-kaleidoscope/discussions) - Questions, ideas, and conversations
- [Issues](https://github.com/dotjesper/windows-kaleidoscope/issues) - Report bugs or request features

*Page revised: May 20, 2026*
