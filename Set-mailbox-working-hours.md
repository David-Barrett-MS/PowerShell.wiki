# Set mailbox working hours

[Set-TenantMailboxWorkingHours.ps1](https://github.com/David-Barrett-MS/PowerShell/blob/main/Exchange/Set-TenantMailboxWorkingHours.ps1) sets legacy calendar working hours in Exchange Online and saves per-mailbox before/after evidence.

It applies one start time, end time, time zone, and set of working days to every mailbox in scope, using `Set-MailboxCalendarConfiguration`. It does not configure different hours for individual days or work locations.

> **Scope warning:** Without `-Filter`, the script processes **all mailboxes returned by `Get-Mailbox -ResultSize Unlimited` within the connected administrator's RBAC scope**. This is not restricted to user mailboxes. Start with one mailbox and `-WhatIf`, then review the evidence before applying changes.

## Prerequisites

- **PowerShell 7.0 or later**, not Windows PowerShell 5.1. Use a PowerShell version supported by your installed ExchangeOnlineManagement module.
- The **ExchangeOnlineManagement** module and an existing connection to the intended Exchange Online tenant.
- Exchange RBAC permissions to enumerate the target mailboxes and run `Get-MailboxCalendarConfiguration` and `Set-MailboxCalendarConfiguration` for them. Cmdlet availability alone does not prove access to every mailbox or parameter.
- A writable output directory with space for two JSON snapshots per mailbox, plus a request file and CSV summary. Evidence contains mailbox addresses, usernames, and working hours; protect it accordingly.

The script does not authenticate or select a tenant. It uses the Exchange session you establish.

### Download and connect

Download the script from the source link above and save it to your current directory:

```powershell
Invoke-WebRequest -Uri 'https://raw.githubusercontent.com/David-Barrett-MS/PowerShell/main/Exchange/Set-TenantMailboxWorkingHours.ps1' `
    -OutFile '.\Set-TenantMailboxWorkingHours.ps1'
```

Review the downloaded script before running it. Install the module if needed, then connect from PowerShell 7:

```powershell
Install-Module ExchangeOnlineManagement -Scope CurrentUser
Import-Module ExchangeOnlineManagement
Connect-ExchangeOnline -UserPrincipalName admin@contoso.com
```

Replace the example account with your administrator account and verify that the connection is to the intended tenant.

## Recommended workflow

### 1. Preview one mailbox

Use an Exchange OPATH filter, not a PowerShell script block:

```powershell
$pilotFilter = "PrimarySmtpAddress -eq 'alex@contoso.com'"

Get-Mailbox -Filter $pilotFilter -ResultSize Unlimited |
    Select-Object DisplayName, PrimarySmtpAddress, RecipientTypeDetails

.\Set-TenantMailboxWorkingHours.ps1 -Filter $pilotFilter -WhatIf
```

This previews the default schedule: **Monday-Friday, 09:00-18:00 UTC**.

`-WhatIf` prevents mailbox updates, but still enumerates mailboxes, reads their settings twice, and writes evidence to disk. It is not an offline simulation or a test of write permissions. A successful preview normally records the mailbox as `Skipped`.

### 2. Apply to the pilot

Set the intended schedule explicitly and request confirmation:

```powershell
$pilotSettings = @{
    Filter                = $pilotFilter
    WorkingHoursStartTime = '09:00:00'
    WorkingHoursEndTime   = '17:30:00'
    WorkingHoursTimeZone  = 'GMT Standard Time'
    WorkDays              = @('Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday')
    OutputDirectory       = 'C:\MailboxWorkingHoursEvidence'
}

.\Set-TenantMailboxWorkingHours.ps1 @pilotSettings -WhatIf
.\Set-TenantMailboxWorkingHours.ps1 @pilotSettings -Confirm
```

Review the preview before running the second command. `-Confirm` prompts before each mailbox update; declining an update still allows the script to collect after evidence.

Verify the pilot independently:

```powershell
Get-MailboxCalendarConfiguration -Identity 'alex@contoso.com' |
    Format-List WorkDays, WorkingHoursStartTime, WorkingHoursEndTime, WorkingHoursTimeZone
```

### 3. Expand to the intended mailboxes

For example, target only user mailboxes:

```powershell
$tenantSettings = @{
    Filter                = "RecipientTypeDetails -eq 'UserMailbox'"
    WorkingHoursStartTime = '09:00:00'
    WorkingHoursEndTime   = '17:30:00'
    WorkingHoursTimeZone  = 'GMT Standard Time'
    OutputDirectory       = 'C:\MailboxWorkingHoursEvidence'
}

Get-Mailbox -Filter $tenantSettings.Filter -ResultSize Unlimited |
    Select-Object DisplayName, PrimarySmtpAddress, RecipientTypeDetails

.\Set-TenantMailboxWorkingHours.ps1 @tenantSettings -WhatIf
```

After reviewing the scope and preview evidence, apply the same settings:

```powershell
.\Set-TenantMailboxWorkingHours.ps1 @tenantSettings
```

`WorkDays` is omitted here, so it defaults to Monday-Friday. Omitted schedule parameters always use script defaults; they do **not** preserve each mailbox's current values.

For a Sunday-Thursday working week, pass individual day names:

```powershell
.\Set-TenantMailboxWorkingHours.ps1 -Filter $pilotFilter `
    -WorkingHoursStartTime '08:00:00' -WorkingHoursEndTime '16:00:00' `
    -WorkingHoursTimeZone 'UTC' `
    -WorkDays Sunday,Monday,Tuesday,Wednesday,Thursday -WhatIf
```

Only if you intend to use the default schedule for every mailbox visible to the connection:

```powershell
.\Set-TenantMailboxWorkingHours.ps1 -WhatIf
# After reviewing the scope and evidence:
.\Set-TenantMailboxWorkingHours.ps1
```

## Parameters

All script-specific parameters are optional.

| Parameter | Type | Default | Purpose |
|---|---|---|---|
| `-Filter` | String | None | Server-side OPATH filter passed to `Get-Mailbox`. Alias: `-MailboxFilter`. Omitted, empty, or whitespace-only means all returned mailboxes within RBAC scope. |
| `-WorkingHoursStartTime` | TimeSpan | `09:00:00` | Local start time in the specified working-hours time zone. |
| `-WorkingHoursEndTime` | TimeSpan | `18:00:00` | Local end time in the same time zone. |
| `-WorkingHoursTimeZone` | String | `UTC` | Time-zone ID validated locally and passed to Exchange. |
| `-WorkDays` | String array | Monday-Friday | One or more individual day names, Monday through Sunday. Use comma-separated values or an array, not the grouped names `Weekdays` or `AllDays`. |
| `-OutputDirectory` | String | `evidence` beside the script | Parent directory for a new, uniquely named evidence subdirectory on every run. |
| `-WhatIf` | Switch | Off | Reads and saves evidence without calling the mailbox update cmdlet. |
| `-Confirm` | Switch | Normal PowerShell confirmation behavior | Requests confirmation before each mailbox update. |

### Time and time-zone rules

- Times must satisfy `00:00:00 <= start < end < 24:00:00`. Overnight intervals, equal start/end times, and an end time of `24:00:00` are rejected before mailbox enumeration.
- Times are interpreted in `WorkingHoursTimeZone`, not automatically in the administrator's or each mailbox's existing time zone.
- `UTC` is fixed throughout the year. `GMT Standard Time` follows UK daylight-saving rules, so it is appropriate for a UK local-time schedule rather than a fixed UTC schedule.
- The time-zone ID must be recognized by the local runtime and accepted by Exchange. You can inspect locally available IDs with `Get-TimeZone -ListAvailable`.

## Evidence and results

The script prints the evidence directory at the start and in its completion message. Each run uses a UTC timestamp and GUID in its directory name so previous runs are not overwritten.

| File | Contents |
|---|---|
| `requested.json` | Start timestamp, filter, requested schedule, `WhatIf` status, and scope description. |
| `summary.csv` | One row per completed mailbox operation, appended as processing progresses. |
| `000001-alex@contoso.com-before.json` | Original working-hours settings saved before any update is attempted. |
| `000001-alex@contoso.com-after.json` | Settings read back after the update decision, including after a skipped or failed update when possible. |

Snapshot filenames use a sequence number and a sanitized, length-limited username, falling back to the primary SMTP address when the user principal name is unavailable. Exchange operations target the primary SMTP address.

Snapshots contain mailbox identity, phase, capture time, working days, start/end times, and working-hours time zone, not the entire calendar configuration.

### Interpreting the summary

The CSV columns are `Mailbox`, `Username`, `State`, `SetAttempted`, `BeforeFile`, `AfterFile`, `StartedUtc`, `CompletedUtc`, and `Error`.

| State | Meaning |
|---|---|
| `Updated` | The Set call succeeded and immediate readback matched the requested hours, time zone, and days. |
| `Skipped` | `-WhatIf` or the confirmation decision prevented the Set call, and after evidence was collected successfully. |
| `Failed` | A before read/save, Set call, after read/save, or readback verification failed. Inspect `Error` and available snapshots. |

`SetAttempted` distinguishes failures before an update from those where an update was attempted. A failed operation does not necessarily mean the mailbox was unchanged. Likewise, `Updated` does not mean the old values differed: the script does not skip an update merely because the mailbox already has the requested settings.

On a successful run, the script returns an object with `Processed`, `Updated`, `Skipped`, `Failed`, and `EvidenceDirectory`:

```powershell
$result = .\Set-TenantMailboxWorkingHours.ps1 -Filter $pilotFilter -WhatIf
$result | Format-List

Import-Csv -LiteralPath (Join-Path $result.EvidenceDirectory 'summary.csv') |
    Format-Table Mailbox, State, SetAttempted, Error -AutoSize
```

This example assumes the filter matched at least one mailbox. With no matches, the successful result has zero counts and the run directory contains `requested.json`, but no `summary.csv` or mailbox snapshots.

Mailbox-level failures normally allow later mailboxes to continue, followed by a terminating error at the end. In that case, use the evidence path printed to the console rather than relying on `$result`. Enumeration/session failures or a summary-write failure can terminate processing early; completed evidence remains, but the summary is not a complete list of the intended scope.

## Troubleshooting and limitations

| Symptom | Action |
|---|---|
| PowerShell version requirement error | Run from PowerShell 7 or later, using a version compatible with your Exchange module. |
| Missing Exchange cmdlet | Install/import ExchangeOnlineManagement as needed and run `Connect-ExchangeOnline` in the same session. |
| Access denied or mailbox not found | Check the tenant connection, target identity, and Exchange RBAC scope/permissions. |
| Invalid filter | Use supported `Get-Mailbox` OPATH properties and syntax. Preview the filter directly with `Get-Mailbox` first. |
| Invalid interval or time-zone error | Check the time rules above and use a time-zone ID recognized locally and by Exchange. |
| `Before:` error | The original settings could not be read/saved, or the primary SMTP identity was missing. The mailbox's Set call is not attempted. |
| `Set:` error | Inspect the error and after snapshot. The server might have applied a partial change even though the call reported failure. |
| `After/verification:` error | After evidence could not be collected/saved, or immediate readback differed from the request. Check the current mailbox settings directly before deciding whether to retry. |
| Output or summary write failure | Check directory permissions, free space, and the printed evidence location. A summary-write failure stops further processing to avoid unlogged changes. |

- Processing is sequential and can take time for large tenants. There is no built-in retry, resume, or automatic rollback.
- Keep the before snapshots if you may need to restore original working-hours values manually with `Set-MailboxCalendarConfiguration`; this is not a full mailbox backup.
- Readback verifies the immediate server response, not later synchronization stability or what every Outlook client displays. This script targets the legacy working-hours fields; do not treat it as verification of modern per-day working hours or location settings.
- Settings are changed on existing mailboxes only. This is a one-time bulk update, not enforcement for future mailboxes or protection against later user/client changes.
- The script is provided as-is, without warranty. Test on a small, authorized scope before a wider rollout.

## References

- [Script source and built-in help](https://github.com/David-Barrett-MS/PowerShell/blob/main/Exchange/Set-TenantMailboxWorkingHours.ps1)
- [Connect to Exchange Online PowerShell](https://learn.microsoft.com/en-us/powershell/exchange/connect-to-exchange-online-powershell)
- [Get-Mailbox and OPATH filters](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/get-mailbox)
- [Get-MailboxCalendarConfiguration](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/get-mailboxcalendarconfiguration)
- [Set-MailboxCalendarConfiguration](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/set-mailboxcalendarconfiguration)