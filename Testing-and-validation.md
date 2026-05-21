Testing and validating scripts locally before deploying them to Microsoft Intune is an essential part of the workflow. This page covers how to use parameters for local testing, run scripts in Windows Sandbox, and verify scripts with PSScriptAnalyzer.

## Testing with parameters

All scripts in this repository declare PowerShell parameters with sensible default values. Microsoft Intune does not support passing parameters at runtime - scripts always execute with the defaults defined in the `param()` block. However, parameters are essential for local testing because they let you validate different scenarios without editing the script.

### Remediation scripts

Remediation detection scripts typically expose thresholds and configuration values as parameters:

```powershell
# Test battery health detection with a lower threshold
.\detect.ps1 -batteryHealthThreshold 50

# Test hard drive health with custom limits
.\detect.ps1 -maxWearValue 80 -maxReadWriteErrors 50 -maxTemperature 55
```

After running a detection script, check the exit code to verify the expected result:

```powershell
.\detect.ps1
echo $LASTEXITCODE
# 0 = compliant (no remediation needed)
# 1 = non-compliant (triggers remediation)
```

If the package includes a remediation script, test both scripts in sequence to simulate the full remediation cycle:

```powershell
# Step 1: Run detection
.\detect.ps1
echo $LASTEXITCODE

# Step 2: If exit code is 1, run remediation
.\remediate.ps1

# Step 3: Run detection again to verify remediation worked
.\detect.ps1
echo $LASTEXITCODE
```

### Platform scripts

Platform scripts often expose more configuration options. The device preparation script, for example, uses a bitmask parameter to enable or disable specific features:

```powershell
# Test with all features enabled (default)
.\device-preparation.ps1 -Features 15

# Test with only rename and OOBE enabled
.\device-preparation.ps1 -Features 3

# Test with a custom prefix and serial number naming
.\device-preparation.ps1 -Prefix "PC" -NamingMethod "%SERIAL%"
```

### Custom compliance discovery scripts

Discovery scripts return JSON output. Run them locally and verify the output matches the expected `SettingName` values in the corresponding `settings.json`:

```powershell
# Run the discovery script and review the JSON output
.\discovery.ps1
```

The output should be a valid JSON object with property names that exactly match the `SettingName` values defined in `settings.json`.

### Preparing for deployment

When you are satisfied with the test results, review the default values in the `param()` block. These defaults are what Microsoft Intune will use when executing the script on devices. If you need different values in production, edit the defaults before uploading.

Scripts that require environment-specific configuration - such as Log Analytics workspace IDs - use placeholder defaults like `'[WorkspaceID]'`. Replace these placeholders with your actual values before uploading to Microsoft Intune.

## Execution context matters

When the Microsoft Intune Management Extension executes a script on a device, it most often runs in **32-bit PowerShell** by default - not 64-bit. This is an important detail because scripts that interact with 64-bit registry hives, system paths, or WMI providers may behave differently or fail entirely when run in a 32-bit process. You should always test scripts in both 32-bit and 64-bit PowerShell to catch these differences before deployment.

The execution context also depends on whether the script runs as **SYSTEM** or as the **logged-on user**. Each remediation package `README.md` specifies the recommended setting for **Run this script using the logged-on credentials** - this determines whether the script runs elevated under the SYSTEM account or in the user's security context. Testing in the wrong context can mask permission issues that only surface in production.

### The 64-bit check pattern

Scripts that require 64-bit PowerShell declare this through the `$runScriptIn64bitPowerShell` condition flag in the `begin` block. When this flag is set to `$true`, the script checks the process architecture at the start of the `process` block and exits with error `B001` if it detects a 32-bit process:

```powershell
begin {
    [bool]$runScriptIn64bitPowerShell = $true
}
process {
    if ($runScriptIn64bitPowerShell -eq $true -and $([System.Environment]::Is64BitProcess) -eq $false) {
        Write-Error -Message "Windows PowerShell 64-bit is required." -Category "ResourceUnavailable" -ErrorId "B001"
        exit 1
    }
    # ...
}
```

When testing locally, run the script in both the x64 and x86 PowerShell tasks. A script with `$runScriptIn64bitPowerShell = $true` should succeed in x64 and exit with error `B001` in x86 - verifying that the guard works correctly.

When deploying to Microsoft Intune, enable **Run script in 64-bit PowerShell** in the script package settings for any script that sets this flag to `$true`.

## Visual Studio Code tasks

The repository includes pre-configured [Visual Studio Code tasks](https://code.visualstudio.com/docs/editor/tasks "Integrate with External Tools via Tasks") that streamline the testing workflow. Run any task from the Command Palette (`Ctrl+Shift+P` > **Tasks: Run Task**).

The PowerShell tasks are designed with interactive prompts that mirror the deployment decisions you make in the Microsoft Intune admin center - 32-bit or 64-bit, standard user or admin, Full Language or Constrained Language Mode. This makes it easy to test the exact combination of conditions your script will encounter in production.

### Launch Windows Sandbox

Opens the `solution.wsb` file to launch a clean Windows Sandbox instance with the solution folder mapped. Use this for safe, isolated testing of scripts that modify registry values or system settings.

### Open PowerShell (x64) in Scripts

Opens a 64-bit PowerShell session with the working directory set to the `solution/` folder. When the task runs, you are prompted to choose:

- **User or Admin** - mirrors the execution context decision in Microsoft Intune. Admin (elevated) simulates scripts that run as SYSTEM, while User simulates scripts that run with logged-on credentials.
- **Language mode** - Full Language or Constrained Language Mode. Choose CLM to verify compatibility in environments secured with AppLocker or Application Control for Business.

### Open PowerShell (x86) in Scripts

Opens a 32-bit PowerShell session with the same prompts as the x64 task. Since the Microsoft Intune Management Extension often defaults to 32-bit PowerShell, testing in x86 is essential for catching architecture-dependent issues. Scripts with `$runScriptIn64bitPowerShell = $true` should exit cleanly with error `B001` when run through this task.

### Run PSScriptAnalyzer

Runs PSScriptAnalyzer against the currently open file. When the task runs, you are prompted to select an analysis profile:

| Profile | Scope |
|:--------|:------|
| Default (Warning + Error) | Standard analysis - recommended for general validation |
| Strict (all severities) | Includes informational rules for thorough review |
| CI (Error only) | Error-level rules only, matching CI pipeline behavior |

The analysis results are displayed in the terminal with a summary report.

> [!NOTE]
> The PSScriptAnalyzer task requires the `PSScriptAnalyzer` module to be installed. Install it with `Install-Module -Name PSScriptAnalyzer -Scope CurrentUser`.

## Windows Sandbox

Windows Sandbox is the preferred environment for final validation. A sandbox instance starts clean every time - no pre-installed modules, no cached state, no leftover registry changes from previous test runs. This matters because it reveals whether a script correctly handles its own prerequisites. If a script depends on a module or a specific system state, running it in Windows Sandbox exposes that dependency immediately rather than having it silently pass on a local machine where the prerequisite already exists.

The local PowerShell tasks are useful for iterating quickly - testing individual sections of a script, validating parameter behavior, or checking exit codes. However, for the final test before uploading to Microsoft Intune, always run the complete script in Windows Sandbox.

The repository includes a `solution.wsb` file that launches [Windows Sandbox](https://learn.microsoft.com/windows/security/application-isolation/windows-sandbox/windows-sandbox-overview "Windows Sandbox overview") with the solution folder mapped as a shared folder.

To use Windows Sandbox:

1. Ensure Windows Sandbox is enabled on your device (Windows 10/11 Pro or Enterprise)
2. Open the `solution/solution.wsb` file - this launches a clean Windows Sandbox instance with the solution folder available
3. Open PowerShell inside the sandbox and navigate to the mapped folder
4. Run the scripts as you would locally

> [!TIP]
> The Visual Studio Code workspace includes a task called **Launch Windows Sandbox** that opens the sandbox directly from the editor.

## External logging

Some scripts in the repository write log files to disk in addition to using `Write-Output` and `Write-Error`. Each package `README.md` indicates whether external logging is enabled under the **External logging** metadata field.

Scripts that use external logging write CMTrace-compatible log files to `%ProgramData%\Microsoft\IntuneManagementExtension\Logs\`. The log format is XML-based and can be viewed in CMTrace or any text editor. Each log entry includes a timestamp, severity level (1=Info, 2=Warning, 3=Error), a component tag that identifies the logical area of the script, and the script name.

When testing scripts with external logging locally, keep the following in mind:

- Scripts running as the current user may not have write access to `%ProgramData%\Microsoft\IntuneManagementExtension\Logs\`. If the script fails to write the log file, check the log path and adjust the default value in the `param()` block to a writable location such as `$Env:TEMP`.
- In Windows Sandbox, the log path will be created automatically if it does not exist - the `Write-Log` function handles directory creation.
- After running a script, review the log file for detailed execution traces that go beyond what `Write-Output` captures. This is especially useful for troubleshooting complex scripts like `device-preparation.ps1`.

The `device-preparation.ps1` platform script exposes the log file path as a parameter, allowing you to redirect logs during testing:

```powershell
.\device-preparation.ps1 -logFilePath "$Env:TEMP\DevicePreparation.log"
```

## PSScriptAnalyzer

All scripts in this repository are verified with [PSScriptAnalyzer](https://learn.microsoft.com/powershell/module/psscriptanalyzer/ "PowerShell Script Analyzer"). The repository includes three analysis profiles in the `.config/` folder:

| Profile | Purpose |
|:--------|:--------|
| `Default.psd1` | Standard analysis - recommended for general validation |
| `Strict.psd1` | Strict analysis with additional rules |
| `CI.psd1` | Continuous integration profile |

To run PSScriptAnalyzer against a script:

```powershell
# Run with the default profile
Invoke-ScriptAnalyzer -Path '.\detect.ps1' -Settings '.\.config\Default.psd1' -ReportSummary

# Run with the strict profile
Invoke-ScriptAnalyzer -Path '.\detect.ps1' -Settings '.\.config\Strict.psd1' -ReportSummary
```

> [!TIP]
> The Visual Studio Code workspace includes a task called **Run PSScriptAnalyzer** that runs analysis on the currently open file.

## Script signing

Signing remediation scripts and platform scripts before uploading to Microsoft Intune is highly recommended. When **Enforce script signature check** is enabled in the script package settings, Microsoft Intune validates the script signature before execution. Without a valid signature from a trusted publisher, the script will not run.

Script signing requires a code signing certificate. The certificate must be in the **Trusted Publishers** certificate store on the target devices, and the certificate authority must be trusted by the device.

To sign a script locally:

```powershell
# Get your code signing certificate
$cert = Get-ChildItem -Path Cert:\CurrentUser\My -CodeSigningCert

# Sign the script
Set-AuthenticodeSignature -FilePath '.\detect.ps1' -Certificate $cert -TimestampServer 'http://timestamp.digicert.com'
```

To verify a script signature:

```powershell
# Check the signature status
Get-AuthenticodeSignature -FilePath '.\detect.ps1'
```

A few things to keep in mind when working with signed scripts:

- Signing must be the last step before uploading - any change to the script after signing invalidates the signature
- Always include a timestamp server when signing so the signature remains valid after the certificate expires
- Test signed scripts in Windows Sandbox to verify the signature is trusted in a clean environment
- Scripts without **Enforce script signature check** use the **Bypass** execution policy in Microsoft Intune

For a deeper look at code signing for Microsoft Intune - including certificate options, signing workflows, and practical considerations - see [Exploring code signing for Microsoft Intune](https://dotjesper.com/2026/exploring-code-signing-for-microsoft-intune/ "Exploring code signing for Microsoft Intune") on dotjesper.com.

## Constrained Language Mode

All scripts are compatible with [PowerShell Constrained Language Mode](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_language_modes "PowerShell Language Modes") (CLM). If your environment enforces CLM through AppLocker or Application Control for Business, you can test scripts under CLM to verify compatibility:

```powershell
# Set Constrained Language Mode for the current session
$ExecutionContext.SessionState.LanguageMode = "ConstrainedLanguage"

# Run the script
.\detect.ps1
```

> [!NOTE]
> Setting `ConstrainedLanguage` mode in a session is a one-way operation - you cannot switch back to `FullLanguage` in the same session. Use a new PowerShell session or Windows Sandbox for CLM testing.

## Questions and issues

If you encounter issues during testing or have questions about script behavior, use the following channels:

- [Discussions](https://github.com/dotjesper/windows-kaleidoscope/discussions) - Questions, ideas, and conversations
- [Issues](https://github.com/dotjesper/windows-kaleidoscope/issues) - Report bugs or request features

*Page revised: May 20, 2026*
