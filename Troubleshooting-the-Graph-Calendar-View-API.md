# Introduction

The [Graph Calendar View API](https://learn.microsoft.com/en-us/graph/api/calendar-list-calendarview?view=graph-rest-1.0&tabs=http) is great for querying calendars, but sometimes a query may result in an unexpected error.  If the error is reproducible (i.e. not transient and the same time range always returns an error), then the most likely cause is a corrupt item in the calendar.  This guide shows how such issues can be investigated and the problem items identified.

# Manual Troubleshooting Steps

A corrupt item in the queried time range can cause Graph to return HTTP 500 with ErrorInternalServerError.  Other errors are likely to have other causes, so this article does not apply to those (though it may also assist in tracking down causes of a 404 error, which can occur with delegate access when permissions don't allow access to an item).  Sometimes the error will only occur with a particular filter applied (especially if these filters are what trigger the corrupted property or whatever else is wrong with the item).

The manual steps to isolate such an issue are as follows:

- Repeat the request with differing time ranges to narrow down the time period of the problematic item.  For example, if the original query time is a 24 hour period, then reduce this in steps to determine which specific time period causes the issue.  The range needs to be reduced as much as possible.
- Once the minimum time range that reproduces the error has been established, items within that range need to be validated.  Ideally we'd hope that there was only one item in the range to be checked (that is the intention of minimising the time range as much as possible).
- Open the user's calendar and see what appointments/meetings are in the problematic time range.
- The quickest fix at this point is usually to delete any such items and recreate them.  Once the items have been deleted, rerun the Calendar View request to confirm the issue no longer occurs.  Then recreate the deleted items, and confirm again.

# Automated Troubleshooting Steps

For a busy calendar, it can take some time to perform the manual steps described above.  I have written a script that can be used to narrow down the problematic time range, which is the most time consuming part of this investigation.  To use this:

- Save [Test-CalendarView.ps1](https://github.com/David-Barrett-MS/PowerShell/blob/main/Graph/Test-CalendarView.ps1) to a folder on your local machine.
- If possible, also download and install Fiddler to capture the HTTP traffic while the script is run.  This is optional, but can provide helpful information (especially in cases where an issue only occurs with a specific filter applied).  You should start the Fiddler capture before running the script, and stop it once complete.
- Collect the OAuth details needed to run the script.  You can use an existing application registration or create a new one.  The script supports both delegated and application permissions.
- Run the script using the relevant parameters to reproduce the issue.  For example, if an error occurs when querying a 24 hour range for a specific mailbox, you could use this:
```
.\Test-CalendarView.ps1 -AppId "appid" -TenantId "tenantid" -StartDate "2023/1/11" -EndDate "2023/1/12" -OutputFolder "c:\temp\Calendar View Diag"
```
If the issue only reproduces when a filter is applied, you can add the relevant filter (which will be appended to the Graph call) as follows:
```
.\Test-CalendarView.ps1 -AppId "appid" -TenantId "tenantid" -StartDate "2023/1/11" -EndDate "2023/1/12" -viewQuery "`$filter=contains(subject, 'test')"
```
- The script splits the time range into half hour periods and queries each in turn.  If there is a corrupt item within a given time range, the error should be reproduced.  If the error only reproduces with a filter applied, then the problematic items will be shown in the Fiddler trace (as the script will retry the request without a filter when an error is returned).
- Once the time range has been determined, open the affected user's calendar and check the items in that range.  Usually it would be a single item causing the issue.
- Make a note of the item details (you could export it or similar, but note that importing the same would likely bring back the issue), then delete it.
- Confirm that the error no longer occurs (e.g. run the script again).
- Recreate the item, and test again.  At this point we'd expect the issue to be resolved.
- Repeat the above three steps for any time range returning an error.