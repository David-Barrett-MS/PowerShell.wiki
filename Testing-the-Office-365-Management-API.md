The Office 365 Management API provides a way to download all the audit logs for a tenant, but cannot by itself be used to search audit logs.  To search the audit logs, the downloaded data needs to be ingested to a suitable data store.  SIEMs can be used for this, or a custom application backed by a suitable data store.

For a small tenant, and for testing purposes, PowerShell can be used both to collect and query audit logs.  This guide gives an example of this.

## Collecting the audit logs

The first step is to [register the application and start the subscriptions](https://github.com/David-Barrett-MS/PowerShell/wiki/Test-ManagementActivityAPI.ps1#register-the-application-in-azure-ad) (no data can be collected before this is done).

The audit logs need to be collected continually to ensure none are missed.  For my test tenant, I set up a Windows task to download all the audit logs that became available during the previous day.  The task runs once a day.  The task itself simply calls a PowerShell script which in turns calls [Test-ManagementActivityAPI.ps1](https://github.com/David-Barrett-MS/PowerShell/wiki/Test-ManagementActivityAPI.ps1):

```PowerShell
$startDate = [DateTime]::Today.AddDays(-6) # The oldest date we can request

try
{
    $lastrun = (Get-Content lastrun.txt | ConvertFrom-Json).value
    if ($lastrun -gt $startDate)
    {
        $startDate = $lastrun
    }
} catch {}

# We want to retrieve the data for any days between the last run and now (up to seven)
while ($startDate -le [DateTime]::Today.AddDays(-1))
{
    .\Test-ManagementActivityAPI.ps1 -RetrieveContent -SaveContentPath "e:\Scripts\API Data" -ListContentDate $startDate -MaxRetrieveContentJobs 25 -AppId "<APP_ID>" -TenantId "<TENANT_ID>" -AppSecretKey "<SECRET_KEY>" -LogFile "E:\Scripts\Retrieve Data.log" -verbose
    $startDate = $startDate.AddDays(1)
}

$startDate | ConvertTo-Json | out-file lastrun.txt
```

The above script logs when it was last run, and attempts to download all logs since that date.  On first run, it will download all previous 7 days logs (as that is the maximum available via the API).

The retrieved logs are dumped in raw format (JSON) to text files in the output folder.

## Searching the audit logs

To query the logs, first of all the raw data needs to be loaded into a queryable collection.  PowerShell makes this very easy (though note that it is inefficient and this technique will not scale up), and I created an array of PowerShell objects (each event being a single object) which can then be queried.

To load the logs into a queryable array, I use the [Get-EventsFromAuditJson.ps1](https://github.com/David-Barrett-MS/PowerShell/blob/main/Office%20365%20Management%20API/Get-EventsFromAuditJson.ps1) script.  e.g.

```ps
.\Get-EventsFromAuditJson.ps1 -SourceFolder "C:\Temp\Management API Data Dump"
```

The script will report how many events were loaded, and they will now be available in the $events variable.  To query for all records of a particular record type, you could use:

```ps
PS C:\Temp\Management API> $events | where-object -FilterScript { $_.recordtype -eq 20} | ft
```

An example response:
```ps
Id                                   RecordType CreationTime        Operation     OrganizationId
--                                   ---------- ------------        ---------     --------------
2cdf5f14-486a-4b4a-b849-65e2432cfc37         20 2023-01-04T10:40:45 CreateFolder  fc69f6a8-90cd-4047-977d-0c7689...
988a9ed4-eecb-4217-95df-da3a73b1b9c9         20 2023-01-04T10:42:59 ShareReport   fc69f6a8-90cd-4047-977d-0c7689...
ab7b71d7-72e4-416a-8d57-4e44028aaffe         20 2023-01-04T10:42:25 ViewReport    fc69f6a8-90cd-4047-977d-0c7689...
908aec02-c806-4561-bd85-9be1c512bd3d         20 2023-01-04T10:42:25 CreateReport  fc69f6a8-90cd-4047-977d-0c7689...
7435a4fb-fec9-4aac-8190-d1faf5f3d1a3         20 2023-01-04T10:41:49 CreateDataset fc69f6a8-90cd-4047-977d-0c7689...
32b078ef-c981-4656-ae34-44477eaf2185         20 2023-01-04T11:20:10 ShareReport   fc69f6a8-90cd-4047-977d-0c7689...
```

## Comparing API data with Purview Export

You can export data from the Purview Portal to a CSV.  This can be used to compare against data collected from the API as the below example shows.  Any events not found in either feed will be added to $missingEvents for further investigation.  If a recent event is missing from the API, likely it is delayed.

```ps
$powerevents = $events | where-object -FilterScript { $_.Workload.StartsWith("PowerPlatform") }
$purviewevents = Import-CSV  -Path "E:\Scripts\demonmaths.co.uk\Analysis\From Purview. (PowerPlatform workload)csv.csv"

# Check each API event is present in Purview export
$missingEvents = @()
foreach ($powerevent in $powerevents) {
	$foundPurviewEvent = $false
	foreach ($purviewevent in $purviewevents) {
		if ($powerevent.Id -eq $purviewevent.RecordId) {
			Write-Host "Found $($purviewevent.RecordId)" -ForegroundColor Green
			$foundPurviewEvent = $true
			break;
		}
	}
	if (!$foundPurviewEvent) {
		$missingEvents += $powerevent
		Write-Host "Missing from Purview: $($powerevent.Id)" -ForegroundColor Red
	}
}

# Check each Purview event is present in API feed
foreach ($purviewevent in $purviewevents) {	
	$foundAPIEvent = $false
	foreach ($powerevent in $powerevents) {
		if ($powerevent.Id -eq $purviewevent.RecordId) {
			Write-Host "Found $($powerevent.Id)" -ForegroundColor Green
			$foundAPIEvent = $true
			break;
		}
	}
	if (!$foundAPIEvent) {
		$missingEvents += $purviewevent
		Write-Host "Missing from API: $($purviewevent.RecordId)" -ForegroundColor Red
	}
}
```


## Important notes

- Please see [Troubleshooting the Office 365 Management API](https://learn.microsoft.com/en-us/office/office-365-management-api/troubleshooting-the-office-365-management-activity-api#frequently-asked-questions-about-the-office-365-management-activity-api) for answers to common questions regarding the API.
- Usually audit events are made available to the Office 365 Management API within an hour or two, but some events may be delayed (per the FAQs linked above).  This means that you need to collate event logs over a long period (i.e. continually) to ensure you have all the available data.  You can't use the Office 365 Management API to download a day's worth of data (for example) and expect to find all the audit logs for that day available in that dataset.  A small percentage of events may be spread out over several days of data collection (especially for large tenants).
- The above PowerShell tests can't be used to comprehensively query the audit logs, because you won't be able to load all the events to be able to search.
- In the sample above I am not securely storing the credentials (I have the secret key for the app registration exposed in the PS file on my lab machine).  Do not do this!  I shouldn't really even be doing that for testing, and will likely revisit the above when I have time to address this.