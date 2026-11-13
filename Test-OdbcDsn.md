# Generic dual-bitness ODBC schema test

Copy **Test-OdbcDsn.ps1** to the client machine. It is standalone: nothing else is required (beyond the DSN connection to test). Run as the Windows user who owns the User DSN.

```powershell
.\Test-OdbcDsn.ps1 -Dsn 'YourUserDsn'
```

Enter database credentials once. The helper supplies them as the usual ODBC UID/PWD options; drivers with nonstandard authentication may instead need authentication configured in the DSN. For integrated authentication, or to leave credentials entirely to the DSN/driver:

```powershell
.\Test-OdbcDsn.ps1 -Dsn 'YourUserDsn' -UseDsnCredentials
```

To supply a credential object:

```powershell
$credential = Get-Credential
.\Test-OdbcDsn.ps1 -Dsn 'YourUserDsn' -Credential $credential
```

The script launches both 32-bit and 64-bit Windows PowerShell, opens the DSN, calls **OdbcConnection.GetSchema('Tables')**, shows up to ten metadata rows, and summarizes connection versus schema-retrieval success separately. It does not issue application SQL or fetch table data. Additional examples:

```powershell
# Column definitions instead of table metadata; driver support varies.
.\Test-OdbcDsn.ps1 -Dsn 'YourUserDsn' -Collection Columns -MaxSchemaRows 20

# Discover the driver's available metadata collections.
.\Test-OdbcDsn.ps1 -Dsn 'YourUserDsn' -Collection MetaDataCollections

# Suppress the metadata preview; increase the per-architecture wall-clock limit.
.\Test-OdbcDsn.ps1 -Dsn 'YourUserDsn' -MaxSchemaRows 0 -TimeoutSeconds 120
```

`-MaxSchemaRows` limits **display**, not the metadata request: GetSchema retrieves the collection. Run against an authorized target and prefer Tables over Columns for an initial check on a large database.

## Reading the result

| Connection | Schema | Meaning |
|---|---|---|
| PASS | PASS | Driver loaded, login succeeded and the requested metadata collection was retrieved |
| FAIL | NOT RUN | Connection failed; inspect all SQLSTATE/native error records, including IM014 for an architecture mismatch |
| PASS | FAIL | Connection works but metadata retrieval failed; check the diagnostic, supported collections and metadata permissions |
| NOT RUN | NOT RUN | Worker could not run, timed out, or returned invalid output; this is not a database diagnosis |

The final message names the architecture(s) that retrieved metadata successfully. The process exits 0 only if **both** architectures retrieve schema; otherwise it exits 1, even if one architecture succeeds. Both results are always attempted.

**Limitations:**

- An empty result is a successful metadata call with zero visible rows, not proof the database has no objects.
- Metadata visibility does not prove SELECT access to the listed tables or success of the original application query.
- No assumption is made that every driver supports every collection. Unsupported collections are reported, not silently replaced with a different test.
- User DSNs are per Windows user. A User DSN linked to a 64-bit driver can appear to a 32-bit process but fail with IM014. The helper neither installs drivers nor changes DSNs; it can also use an existing System DSN.
- The parent can run in Windows PowerShell 5.1 or PowerShell 7 on 64-bit Windows; workers use the installed 32-bit/64-bit Windows PowerShell 5.1. Script policy must permit each worker; it is not bypassed.
- Credentials cross the process boundary through a Windows-protected serialized payload on standard input, not a file or command-line argument. No credential/connection string is logged by the helper. Drivers may still place sensitive details in diagnostics; review output before sharing.
- Each worker has a default 90-second wall-clock limit. A hung worker is stopped by its own process handle; the other architecture is still tested.
- The script does not change TLS, server, database, schema, authentication policy or permissions. A configured driver initialization statement can run when it opens a connection; ensure the DSN itself is appropriate for the test.

Primary references:
- https://learn.microsoft.com/en-us/dotnet/api/system.data.odbc.odbcconnection.getschema
- https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/odbc-schema-collections
- https://learn.microsoft.com/en-us/troubleshoot/sql/connect/odbc-tool-displays-32-bit-64-bit
