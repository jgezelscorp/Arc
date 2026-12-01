# Azure Arc SQL Extension Scripts

Scripts for discovering Azure Arc-enabled servers with SQL Server and installing the Azure Arc SQL Server extension (`WindowsAgent.SqlServer` / `LinuxAgent.SqlServer`) on machines that are already Arc-enabled.

## Contents

| Script | Type | Purpose |
| --- | --- | --- |
| [`List_ArcEnabled_Hosts_With_SQL_Installed.kql`](./List_ArcEnabled_Hosts_With_SQL_Installed.kql) | Azure Resource Graph (KQL) | Lists Arc-enabled machines that have discovered SQL Server instances along with their SQL extension installation status. |
| [`Install_SQL_Extension_when_Allready_Arc_Enabled.ps1`](./Install_SQL_Extension_when_Allready_Arc_Enabled.ps1) | PowerShell (`Az`) | Enumerates Arc-enabled machines (directly from Azure or from a CSV) and installs the Azure Arc SQL extension with interactive selection, opt-out tag checks, and `-WhatIf` support. |

## Recommended Workflow

1. **Discover SQL hosts** — Run `List_ArcEnabled_Hosts_With_SQL_Installed.kql` in Azure Resource Graph Explorer (or via Azure CLI) to inspect Arc-enabled machines with discovered SQL instances and check which ones already have the SQL extension. Optionally export the result to CSV.
2. **Dry-run the deployment** — Run `Install_SQL_Extension_when_Allready_Arc_Enabled.ps1` with `-WhatIf` (targeting a subscription, resource group, machine list, or the exported CSV) to review pre-selected machines and skip reasons.
3. **Install the extension** — Run the script without `-WhatIf`, refine your selection in the interactive picker (or export a filtered CSV to edit and re-run), and deploy.

---

## `List_ArcEnabled_Hosts_With_SQL_Installed.kql`

An Azure Resource Graph query that joins:

- `Microsoft.HybridCompute/machines` (Arc-enabled servers)
- `Microsoft.AzureArcData/sqlServerInstances` (inner join — returns machines with discovered SQL Server instances)
- `Microsoft.HybridCompute/machines/extensions` (left outer join — checks for `WindowsAgent.SqlServer` and `LinuxAgent.SqlServer`)

### Output Columns

| Column | Description |
| --- | --- |
| `subscriptionId` | Azure subscription ID |
| `resourceGroup` | Resource group name |
| `machineName` | Arc-enabled machine name |
| `machineResourceId` | Lowercased ARM resource ID of the Arc machine |
| `osType` | Operating system type (`Windows`, `Linux`, etc.) |
| `location` | Azure region |
| `machineStatus` | Arc agent status (e.g., `Connected`, `Disconnected`) |
| `sqlInstanceCount` | Number of discovered SQL Server instances on the host |
| `sqlInstances` | Set of discovered SQL Server instance names |
| `sqlVersions` | Set of discovered SQL Server versions |
| `sqlEditions` | Set of discovered SQL Server editions |
| `sqlLicenseTypes` | Set of SQL Server license types |
| `sqlExtensionCount` | Number of matching SQL extensions installed |
| `sqlExtensionNames` | Set of installed SQL extension names |
| `sqlExtensionInstalled` | Boolean indicating whether a SQL extension is installed |
| `sqlExtensionInstalledCheckbox` | Visual indicator (`[x]` or `[ ]`) |

### How to Run

- **Azure Portal**: Open **Resource Graph Explorer**, paste the contents of `List_ArcEnabled_Hosts_With_SQL_Installed.kql`, and run the query. Use **Download as CSV** if you want to feed the result into `-InputCsvPath` in the PowerShell script.
- **Azure CLI**:
  ```bash
  az graph query -q "$(cat List_ArcEnabled_Hosts_With_SQL_Installed.kql)"
  ```

---

## `Install_SQL_Extension_when_Allready_Arc_Enabled.ps1`

Installs the Azure Arc SQL Server extension (`Microsoft.AzureData`) on already Arc-enabled machines in a target subscription.

### Prerequisites

- PowerShell with the `Az.Accounts` and `Az.Resources` modules installed:
  ```powershell
  Install-Module Az.Accounts, Az.Resources -Scope CurrentUser
  ```
- Signed-in Azure session (`Connect-AzAccount`) with permissions to read Arc machines/tags and deploy extensions (`Microsoft.HybridCompute/machines/extensions/write`).
- The `Microsoft.AzureArcData` resource provider registered in the target subscription:
  ```powershell
  Register-AzResourceProvider -ProviderNamespace Microsoft.AzureArcData
  ```
  *(The script checks registration and emits a warning if it is not registered.)*

### Key Behavior & Safeguards

- **SQL detection pre-selection**: By default, only machines where the Arc agent detected SQL Server (`properties.detectedProperties.mssqldiscovered = true`) are pre-selected. Use `-IncludeMachinesWithoutSqlDetected` to pre-select all eligible machines.
- **Opt-out tag enforcement**: Respects the `ArcSQLServerExtensionDeployment = Disabled` tag at the machine, resource group, or subscription scope. Override with `-IgnoreOptOutTag`.
- **Interactive machine picker**: Displays detected machines with OS, SQL detection, and opt-out status:
  - `Up` / `Down`: Move cursor (machines that already have the SQL extension are locked)
  - `Space`: Toggle selection
  - `C`: Continue and install on selected machines
  - `E`: Export selected machines to `-ExportCsvPath` (using the exact columns expected by `-InputCsvPath`, so the file can be edited and re-used)
  - `Q` / `Esc`: Quit without making changes
  - When console input is redirected (non-interactive), the script automatically continues with the pre-selected machines.
- **Connection state check**: Skips machines whose Arc status is not `Connected` unless `-AllowNonConnected` is specified.
- **Automatic upgrades**: Both `AutoUpgradeMinorVersion` and `EnableAutomaticUpgrade` default to `$true`.
- **Dry-run support**: Supports `-WhatIf` and `-Confirm` (`SupportsShouldProcess`) without blocking the subscription context switch.
- **Reporting**: Prints final `Installed`, `Skipped`, and `Failed` counts along with per-machine failure details, skip reasons, and a full detected-machines summary table.

### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `-SubscriptionId` | `string` (GUID) | *Required* | Target Azure subscription ID. |
| `-ResourceGroupName` | `string` | — | Limit discovery/CSV filtering to a single resource group. |
| `-MachineNames` | `string[]` | — | Limit to specific Arc machine names (case-insensitive). |
| `-InputCsvPath` | `string` | — | Path to a CSV file (e.g. exported from the KQL query or from this script). Expects `machineResourceId` or both `machineName` and `resourceGroup` (plus optional `subscriptionId`). |
| `-TargetOs` | `Windows` \| `Linux` \| `Both` | `Windows` | Operating system types to install the extension on. |
| `-WindowsExtensionName` | `string` | `WindowsAgent.SqlServer` | Extension resource name for Windows machines. |
| `-WindowsExtensionType` | `string` | `WindowsAgent.SqlServer` | Extension type for Windows machines. |
| `-LinuxExtensionName` | `string` | `LinuxAgent.SqlServer` | Extension resource name for Linux machines. |
| `-LinuxExtensionType` | `string` | `LinuxAgent.SqlServer` | Extension type for Linux machines. |
| `-Publisher` | `string` | `Microsoft.AzureData` | Extension publisher name. |
| `-TypeHandlerVersion` | `string` | `1.1` | Extension type handler version. |
| `-ApiVersion` | `string` | `2023-10-03-preview` | ARM API version used when creating the extension resource. |
| `-AutoUpgradeMinorVersion` | `bool` | `$true` | Enables automatic minor version upgrades for the extension. |
| `-EnableAutomaticUpgrade` | `bool` | `$true` | Enables Azure automatic extension upgrades. |
| `-LicenseType` | `Paid` \| `PAYG` \| `LicenseOnly` | — | Optional SQL Server license type written to extension `settings` (unless already set in `-SettingsJsonFile`). Selecting `PAYG` emits a billing warning. |
| `-IncludeMachinesWithoutSqlDetected` | `switch` | `$false` | Pre-selects machines even if `mssqldiscovered` is not `true`. |
| `-IgnoreOptOutTag` | `switch` | `$false` | Ignores the `ArcSQLServerExtensionDeployment = Disabled` opt-out tag. |
| `-SettingsJsonFile` | `string` | — | Path to a JSON file containing public extension `settings`. |
| `-ProtectedSettingsJsonFile` | `string` | — | Path to a JSON file containing `protectedSettings`. |
| `-ForceReinstall` | `switch` | `$false` | Reinstalls the SQL extension even if it already exists. |
| `-PerMachineTimeoutMinutes` | `int` (1–120) | `15` | Timeout per machine for the extension deployment job. |
| `-AllowNonConnected` | `switch` | `$false` | Attempts installation even if the Arc machine status is not `Connected`. |
| `-ExportCsvPath` | `string` | `.\arc-machines-<timestamp>.csv` | Output path used when pressing `E` (Export) in the interactive picker. |

### Usage Examples

**1. Dry-run across a subscription (Windows SQL servers only):**
```powershell
.\Install_SQL_Extension_when_Allready_Arc_Enabled.ps1 `
    -SubscriptionId "00000000-0000-0000-0000-000000000000" `
    -WhatIf
```

**2. Target a single resource group for both Windows and Linux with `LicenseOnly`:**
```powershell
.\Install_SQL_Extension_when_Allready_Arc_Enabled.ps1 `
    -SubscriptionId "00000000-0000-0000-0000-000000000000" `
    -ResourceGroupName "rg-arc-sql" `
    -TargetOs Both `
    -LicenseType LicenseOnly
```

**3. Install using a CSV exported from `List_ArcEnabled_Hosts_With_SQL_Installed.kql`:**
```powershell
.\Install_SQL_Extension_when_Allready_Arc_Enabled.ps1 `
    -SubscriptionId "00000000-0000-0000-0000-000000000000" `
    -InputCsvPath ".\arc-sql-hosts.csv"
```

**4. Target explicit machines with custom extension settings:**
```powershell
.\Install_SQL_Extension_when_Allready_Arc_Enabled.ps1 `
    -SubscriptionId "00000000-0000-0000-0000-000000000000" `
    -MachineNames "sql-vm-01", "sql-vm-02" `
    -SettingsJsonFile ".\sql-extension-settings.json"
```