# Summary

[Test-ManagementActivityAPI.ps1](https://github.com/David-Barrett-MS/PowerShell/blob/main/Office%20365%20Management%20API/Test-ManagementActivityAPI.ps1) is a PowerShell script that demonstrates how to connect to and interact with the [Office 365 Management API](https://learn.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-reference).

# Using the script to collect audit events

The following procedure describes the full process for registering an application, enabling a subscription, and then downloading the data from that subscription (which for a new subscription will only be available 24 hours after creation).

## Register the application in Azure AD

The manual process to register an application is described here: [Register your application in Azure AD](https://learn.microsoft.com/en-us/office/office-365-management-api/get-started-with-office-365-management-apis#register-your-application-in-azure-ad)

The script can automate this process so long as you have the correct permissions in the tenant.  From a PowerShell console, run the following:

```
.\Test-ManagementActivityAPI.ps1 -RegisterAzureApplication -AzureApplicationName "ManagementAPITest"
```

When you run the above, the script will install any PowerShell modules required for the registration (you will be prompted) - AzureAD and any dependencies are required.

Note that by default, the application is registered with all known permissions (so that it can retrieve all reports).  To only enable specific permissions, you can use the `-AzureApplicationRequiredPermissions` parameter to specify.

On successful registration, you will be shown the Tenant Id, application secret key and Azure Application Id.  Make a note of all of these as they are what are needed for further access to the management API.

**IMPORTANT:
Once the application is registered, you will need to consent to the permissions.  The script doesn't do this part automatically - a global administrator must log into the Azure Portal and grant consent for the new application registration.  If consent isn't granted, all the following steps will fail (with a permission error).**

## Start the subscription

To start collecting data, the subscription must be started:

```
.\Test-ManagementActivityAPI.ps1 -Start -AppId "AppId" -TenantId "TenantId" -AppSecretKey "SecretKey"
```

AppId, TenantId and SecretKey in the above are those from the application registration in the first step.  The above will enable the subscription for all known content types (to specify just one content type, you can use the `-ContentType` parameter).

Assuming no errors are displayed during this step, the subscription will now be active and start collecting audit data.  Note that this can take up to 24 hours, so the next steps should not be run until at least 24 hours have passed.

## Retrieve audit data

To test audit data retrieval (after at least 24 hours have passed since starting the subscription):

```
.\Test-ManagementActivityAPI.ps1 -RetrieveContent -SaveContentPath "c:\temp\auditdata" -AppId "AppId" -TenantId "TenantId" -AppSecretKey "SecretKey"
```

The above will list all content blobs that have become available in the previous 24 hours and then download and save them to the given path.  If data is downloaded and saved without error, then this final step confirms that the subscription is working properly.


# Script Documentation

## [Start a subscription](https://docs.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-reference#start-a-subscription)
```
.\Test-ManagementActivityAPI.ps1 -Start -AppId "AppId" -TenantId "TenantId" -AppSecretKey "SecretKey"
```

This call will start subscribing to all audit logs.  To subscribe to a specific type (e.g. audit.general), you can use the -ContentType parameter.  Note that it can take up to 12 hours before any data is returned from the subscription.

## [Stop a subscription](https://docs.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-reference#stop-a-subscription)
```
.\Test-ManagementActivityAPI.ps1 -Stop -AppId "AppId" -TenantId "TenantId" -AppSecretKey "SecretKey"
```

The above will stop the subscription meaning that no further logs will be collected.

## [List current subscription](https://docs.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-reference#list-current-subscriptions)
```
.\Test-ManagementActivityAPI.ps1 -List -AppId "AppId" -TenantId "TenantId" -AppSecretKey "SecretKey"
```

This will list the current subscriptions.

## [List available content](https://docs.microsoft.com/en-us/office/office-365-management-api/office-365-management-activity-api-reference#list-available-content)
```
.\Test-ManagementActivityAPI.ps1 -ListContent -AppId "AppId" -TenantId "TenantId" -AppSecretKey "SecretKey"
```

The will list all the content made available the previous day.  You can add `-RetrieveContent -SaveContentPath "c:\temp\auditdata"` to download the available content and save it (each content blob will be written to its own file in the specified path).


# Parameters

`-AppId`: Application Id (obtained when registering the application in Azure AD.

`-AppSecretKey`: Application secret key (obtained when registering the application in Azure AD).

`-AppAuthCertificate`: Authentication certificate (certificate must include the private key as this is used to identify the application as registered in Azure).

`-AppRedirectURI`: Redirect URI for the application (as registered in Azure AD).

`-TenantId`: Tenant Id.

`-PublisherId`: Publisher Id (this is the tenant Id of the publisher - if specified, the publisher's quota will be used).

`-Start`: Start subscription.  If ContentType not specified, will attempt to enable all.

`-WebhookAddress`: Webhook address (URL to which audit logs will be sent).  Note that webhooks are no longer recommended.

`-ContentType`: Which audit logs do we want to retrieve?  Default is general audit logs.  Can be left blank when starting subscriptions to enable collection of all types.

`-Stop`: Stop subscription.

`-List`: List current subscriptions.

`-ListContent`: List available content.

`-RetrieveContent`: Retrieve available content (implies -ListContent, but retrieves the content as well as the location of the content).

`-SaveContentPath`: Downloaded content will be saved to this path (each content blob will be a separate text file).

`-ListContentDate`: Date for which to retrieve content.

`-RegisterAzureApplication`: If specified, the script attempts to register an application in Azure using the given parameters (and with permission to access Management API logs).

`-AzureApplicationName`: Name of the application to register in Azure (required when -RegisterAzureApplication specified).

`-AzureApplicationRequiredPermissions`: Permissions that the application will require (these are all application permissions as this script authenticates as application).

`-LogFile`: Log file - activity is logged to this file.

`-DebugPath`: HTTP trace file - all HTTP request and responses will be logged to this file.