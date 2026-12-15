# [ImportExport-Messages.ps1](https://github.com/David-Barrett-MS/PowerShell/blob/main/Graph/ImportExport-Messages.ps1)

## Overview

This PowerShell script demonstrates how to export and import email messages to/from Exchange Online mailboxes using Microsoft Graph's mailbox import/export APIs. The script supports three main scenarios:

1. **Export messages** from a mailbox to the file system
2. **Import messages** from the file system to a mailbox
3. **Copy messages** between mailboxes (export and import in one operation)

The script uses the Microsoft Graph beta endpoint for mailbox administration and supports both application (app-only) and delegated permissions.

## Prerequisites

- **Microsoft Graph API Permissions**: Register the application in Microsoft Entra ID (Azure AD) and configure the permissions below for the operations you use. Select **Application** permissions for app-only authentication or **Delegated** permissions for interactive authentication.
- **PowerShell 5.1 or higher** (PowerShell 7.4+ recommended for timeout support)
- **Azure AD Application Registration** with:
  - Application (client) ID
  - Tenant ID
  - Client secret (for app-only) OR redirect URL (for delegated permissions)

### Required permissions by API call

The script uses both the beta mailbox import/export APIs and the v1.0 mail folder APIs. Permissions for one API family do not replace permissions for the other.

| Script operation and documented API | Application permission (app-only) | Delegated permission (work or school account) |
|---|---|---|
| Resolve a source or target folder: [`GET /users/{id}/mailFolders/{id}`](https://learn.microsoft.com/en-us/graph/api/mailfolder-get?view=graph-rest-1.0) | `Mail.ReadBasic.All` | `Mail.ReadBasic` |
| Find nested folders and enumerate subfolders: [`GET /users/{id}/mailFolders/{id}/childFolders`](https://learn.microsoft.com/en-us/graph/api/mailfolder-list-childfolders?view=graph-rest-1.0) | `Mail.ReadBasic.All` | `Mail.ReadBasic` |
| Create missing target folders with `-CreateFolders`: [`POST /users/{id}/mailFolders/{id}/childFolders`](https://learn.microsoft.com/en-us/graph/api/mailfolder-post-childfolders?view=graph-rest-1.0) | `Mail.ReadWrite` | `Mail.ReadWrite` |
| List source items and read each item's metadata: [`GET /admin/exchange/mailboxes/{id}/folders/{id}/items`](https://learn.microsoft.com/en-us/graph/api/mailboxfolder-list-items?view=graph-rest-beta) and [`GET .../items/{id}`](https://learn.microsoft.com/en-us/graph/api/mailboxitem-get?view=graph-rest-beta) | `MailboxItem.Read.All` | `MailboxItem.Read` |
| Export source item data: [`POST /admin/exchange/mailboxes/{id}/exportItems`](https://learn.microsoft.com/en-us/graph/api/mailbox-exportitems?view=graph-rest-beta) | `MailboxItem.Export.All` | `MailboxItem.Export` |
| Create a target import session: [`POST /admin/exchange/mailboxes/{id}/createImportSession`](https://learn.microsoft.com/en-us/graph/api/mailbox-createimportsession?view=graph-rest-beta) | `MailboxItem.ImportExport.All` | `MailboxItem.ImportExport` |

These are the least-privileged permissions documented for each call. `Mail.Read` or `Mail.ReadWrite` also covers folder reads in place of `Mail.ReadBasic.All` (application) or `Mail.ReadBasic` (delegated). `MailboxItem.ReadWrite.All` / `MailboxItem.ReadWrite` can replace the corresponding `MailboxItem.Read.All` / `MailboxItem.Read` permission. `MailboxItem.ImportExport.All` / `MailboxItem.ImportExport` also covers export, so a separate export permission is unnecessary when importing and exporting.

### Permission sets by scenario

For mailboxes owned by the signed-in user in delegated mode, or accessible to the application in app-only mode:

| Scenario | Application permissions (app-only) | Delegated permissions |
|---|---|---|
| Export to the file system | `Mail.ReadBasic.All`, `MailboxItem.Read.All`, `MailboxItem.Export.All` | `Mail.ReadBasic`, `MailboxItem.Read`, `MailboxItem.Export` |
| Import from the file system into existing folders | `Mail.ReadBasic.All`, `MailboxItem.ImportExport.All` | `Mail.ReadBasic`, `MailboxItem.ImportExport` |
| Copy between mailboxes | `Mail.ReadBasic.All`, `MailboxItem.Read.All`, `MailboxItem.ImportExport.All` | `Mail.ReadBasic`, `MailboxItem.Read`, `MailboxItem.ImportExport` (subject to mailbox access restrictions below) |

- **With `-CreateFolders`**: Replace the folder-read permission with `Mail.ReadWrite` for the target mailbox. The mailbox item permissions are still required.
- **Consent**: All application permissions require administrator consent. Delegated `MailboxItem.Export` and `MailboxItem.ImportExport` also require administrator consent; see the [permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference). Grant consent before running the script. It requests Graph tokens using `.default`, so adding permissions requires granting the new consent and obtaining a new token.
- **Delegated mailbox access**: Delegated permissions do not grant unrestricted access to other users' mailboxes. For the v1.0 folder calls against shared or delegated mailboxes, use `Mail.Read.Shared` for reads or `Mail.ReadWrite.Shared` for folder creation, and ensure the signed-in user has the corresponding mailbox/folder access. See [shared or delegated folder access](https://learn.microsoft.com/en-us/graph/outlook-share-messages-folders). These shared-mail permissions do not replace the beta `MailboxItem.*` permissions or grant cross-mailbox access to those APIs. Use app-only authentication for unattended cross-mailbox copies.
- **Import upload**: The URL returned by `createImportSession` is preauthenticated. The subsequent upload does not require an additional Graph permission or an Authorization header.
- **Not required**: `MailboxSettings.ReadWrite` is not used by this script and does not authorize the calls above. Personal Microsoft accounts are not supported by the beta mailbox import/export APIs.

## Authentication

The script supports two authentication flows:

### Application Permissions (App-Only Flow)
Use this for unattended scenarios where you need to access mailboxes without user interaction.

```powershell
$clientId = "your-app-id"
$tenantId = "your-tenant-id"
$secretKey = "your-client-secret"
```

### Delegated Permissions (Interactive Flow)
Use this when accessing mailboxes as the authenticated user.

```powershell
$clientId = "your-app-id"
$tenantId = "your-tenant-id"
$redirectUrl = "http://localhost/code"
# Omit -AppSecretKey parameter
```

## Usage Scenarios

### Scenario 1: Export Messages to File System

Export messages from specific folders in a mailbox to the local file system. Messages are saved as JSON files with accompanying metadata files.

**Basic Export:**
```powershell
.\ImportExport-Messages.ps1 `
    -AppId $clientId `
    -TenantId $tenantId `
    -AppSecretKey $secretKey `
    -SourceMailbox "user@contoso.com" `
    -Folders @("Inbox","SentItems") `
    -ExportPath "C:\temp\mbxexport"
```

**Export with Subfolders:**
```powershell
.\ImportExport-Messages.ps1 `
    -AppId $clientId `
    -TenantId $tenantId `
    -AppSecretKey $secretKey `
    -SourceMailbox "user@contoso.com" `
    -Folders @("Inbox") `
    -IncludeSubfolders `
    -ExportPath "C:\temp\mbxexport"
```

### Scenario 2: Import Messages from File System

Import previously exported messages from the file system into a target mailbox. The script automatically detects folder structure from the export path.

**Basic Import:**
```powershell
.\ImportExport-Messages.ps1 `
    -AppId $clientId `
    -TenantId $tenantId `
    -AppSecretKey $secretKey `
    -TargetMailbox "newuser@contoso.com" `
    -ImportPath "C:\temp\mbxexport" `
    -CreateFolders
```

The `-CreateFolders` switch ensures that folders are created in the target mailbox if they don't already exist.

### Scenario 3: Copy Messages Between Mailboxes

Copy messages directly from one mailbox to another. This combines export and import operations.

**Copy Specific Folders:**
```powershell
.\ImportExport-Messages.ps1 `
    -AppId $clientId `
    -TenantId $tenantId `
    -AppSecretKey $secretKey `
    -SourceMailbox "olduser@contoso.com" `
    -TargetMailbox "newuser@contoso.com" `
    -Folders @("Inbox","SentItems") `
    -CreateFolders
```

**Copy with Subfolders:**
```powershell
.\ImportExport-Messages.ps1 `
    -AppId $clientId `
    -TenantId $tenantId `
    -AppSecretKey $secretKey `
    -SourceMailbox "olduser@contoso.com" `
    -TargetMailbox "newuser@contoso.com" `
    -Folders @("Inbox") `
    -IncludeSubfolders `
    -CreateFolders
```

## File Structure

When exporting messages, the script creates the following file structure:

```
ExportPath\
├── Inbox\
│   ├── message-id-1.json
│   ├── message-id-1.metadata.json
│   ├── message-id-2.json
│   ├── message-id-2.metadata.json
│   └── Subfolder\
│       ├── message-id-3.json
│       └── message-id-3.metadata.json
└── SentItems\
    ├── message-id-4.json
    └── message-id-4.metadata.json
```

- **`.json` files**: Contain the exported message data (message content)
- **`.metadata.json` files**: Contain message metadata (ID, received date, etc.)

## Advanced Options

### Logging and Tracing

**Enable logging to file:**
```powershell
.\ImportExport-Messages.ps1 `
    -AppId $clientId `
    -TenantId $tenantId `
    -AppSecretKey $secretKey `
    -SourceMailbox "user@contoso.com" `
    -Folders @("Inbox") `
    -ExportPath "C:\temp\mbxexport" `
    -LogToFile
```

This creates a `.log` file with the same name as the script.

**Enable Graph API call tracing:**
```powershell
.\ImportExport-Messages.ps1 `
    -AppId $clientId `
    -TenantId $tenantId `
    -AppSecretKey $secretKey `
    -SourceMailbox "user@contoso.com" `
    -Folders @("Inbox") `
    -ExportPath "C:\temp\mbxexport" `
    -TraceGraphCalls
```

This creates a `.trace` file with detailed Graph API requests and responses.

### Well-Known Folder Names

The script supports the following well-known folder names (case-insensitive):

- `archive`
- `clutter`
- `conflicts`
- `conversationhistory`
- `deleteditems`
- `drafts`
- `inbox`
- `junkemail`
- `localfailures`
- `msgfolderroot`
- `outbox`
- `recoverableitemsdeletions`
- `scheduled`
- `searchfolders`
- `sentitems`
- `serverfailures`
- `syncissues`

## Statistics and Reporting

At the end of execution, the script displays detailed statistics including:

- Total folders processed
- Export operations (successful/failed)
- Import operations (successful/failed)
- File system save operations (successful/failed)
- Average throughput (MB/second)
- Total duration

## Error Handling

The script includes error handling, but should not be considered resilient:

- Failed exports are logged but don't stop processing
- Import failures are tracked and reported in statistics
- Network errors include retry logic with exponential backoff
- All errors are logged with detailed information

## Notes and Limitations

- **API Endpoint**: Uses Microsoft Graph beta endpoint (`/beta/admin/exchange/mailboxes`)
- **Authentication Token**: Automatically refreshed when approaching expiration
- **Folder Caching**: Folder paths are cached per mailbox to improve performance
- **File Naming**: Exported files use the message ID as the filename
- **Import Mode**: When importing, the folder structure is determined from the file system path

## Troubleshooting

### Common Issues

**"Error: TargetMailbox is required when ImportPath is specified"**
- Ensure you specify `-TargetMailbox` parameter when importing from file system

**"Error: SourceMailbox is required for export mode"**
- Ensure you specify `-SourceMailbox` parameter when exporting

**"Failed to obtain OAuth token"**
- Verify your Application ID, Tenant ID, and Client Secret are correct
- Ensure the application has proper permissions granted in Azure AD
- For delegated permissions, ensure the redirect URL matches your app registration

**"Folder path could not be resolved"**
- Verify the folder exists in the mailbox
- Check folder name spelling (case-insensitive)
- For custom folders, ensure the full path is correct (e.g., `Inbox\MyFolder`)

## Resource Links

- [Microsoft Graph Mailbox Import/Export Overview](https://learn.microsoft.com/en-us/graph/mailbox-import-export-concept-overview)
- [Microsoft Graph Mail Folder Resource](https://learn.microsoft.com/en-us/graph/api/resources/mailfolder?view=graph-rest-1.0)

---

## Parameter Reference

### Authentication Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| **AppId** | String | Yes | Application (client) ID obtained when registering the application in Azure AD |
| **AppSecretKey** | String | No | Application client secret key. If not specified, delegated permissions flow is used |
| **RedirectUrl** | String | No | Redirect URL specified when registering the application in Azure AD. Default: `http://localhost/code`. Required for delegated permissions |
| **TenantId** | String | No | Tenant ID. Default: `common` (multi-tenant). For single-tenant apps, specify your tenant ID |
| **User** | String | No | User principal name or "me" to access as the authenticating user. Default: `me` |
| **ConnectionTimeout** | Int | No | Timeout in seconds for HTTP requests (0-300). Default: 30. Only works with PowerShell 7.4+ |

### Mailbox Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| **SourceMailbox** | String | No | Source mailbox email address. Required for export operations |
| **TargetMailbox** | String | No | Target mailbox email address. Required for import operations and mailbox-to-mailbox copies |
| **Folders** | Array | No | Array of folder names to process. Default: `@("Inbox")`. Only used in export mode |
| **CreateFolders** | Switch | No | If specified, folders will be created in the target mailbox if they don't exist |
| **IncludeSubfolders** | Switch | No | If specified, subfolders of the specified folders will also be processed |

### File System Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| **ExportPath** | String | No | Path where exported messages will be saved. Required when exporting to file system |
| **ImportPath** | String | No | Path from where messages will be imported. Required when importing from file system |

### Logging and Debug Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| **LogToFile** | Switch | No | If specified, activity is logged to a file (script name with `.log` appended) |
| **TraceGraphCalls** | Switch | No | If specified, all Graph API calls are logged to a trace file (script name with `.trace` appended) |

### Notes on Required Parameters

- **Export Mode**: Requires `-SourceMailbox` and `-Folders`
- **Import Mode**: Requires `-ImportPath` and `-TargetMailbox`
- **Copy Mode**: Requires `-SourceMailbox`, `-TargetMailbox`, and `-Folders`

