
# Host object
A host object has a large amount of attributes as well as lists of referenced objects that could be accessed. The following attributes are directly accessible: 

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Hostname      | String | Hostname of the system |
| Domain        | String | Name of the hosts domain |
| DomainRole    | String | Role of the host in current domain (e.g., `MemberServer` or `PrimaryDomainController`) | 
| OSVersion     | String | Version number (e.g., `10.0.14393` ) |
| OSBuildNumber | String | Build number (e.g., `14393` ) |
| OSName | String | Name of the OS (e.g., `Microsoft Windows Server 2016 Standard` ) |
| OSInstallDate | DateTime | Installation date of system / image |
| OSProductType | String |  (e.g., `WorkStation`, `Server`, `DomainController` ) |
| LogonServer | String | Name of the logon server (e.g., `\\DC` ) |
| TimeZone | String | Name of time zone (e.g., `(UTC+01:00) Amsterdam, Berlin, Bern, Rome, Stockholm, Vienna`|
| KeyboardLayout | String | Layout of current keyboard (e.g., `de-DE`) |
| HyperVisorPresent | Boolean | `True` if running as VM, `False` when native system|
| DeviceGuardSmartStatus | String |Verifies if Device Guard is Enabled or Disabled (e.g., `Off`) |
| SystemGroup | String | Name of the system group specified as parameter when executing collector script (e.g., `PCS7`) |
| Location | String | Name of the location specified as parameter when executing collector script (e.g., `Production Area 1`) |
| Label | String | Name of the LABEL specified as parameter when executing collector script (e.g., `Inventory Name/Number`) |
| LastUpdate | DateTime | Date of last Windows update (e.g., `2019-09-07 00:00:00`) |
| CollectionDate | DateTime | Date and time when the collector script was executed (e.g., `2026-11-14 09:30:15`). Empty for results of older collector versions without this field |
| Whoami | String | Name of user account in which context the script was executed (e.g., `Administrator`)|
| WhoamiIsAdmin | Boolean | Specifies if the current user (see whoami) is member of Administrators group |
| PSVersion |String | active PowerShell version which was used to run the script (e.g., `5.1.17763.592`) |
| PS2Installed | Boolean | Specifies if PowerShell version 2.0 is installed |
| PSScriptBlockLogging |String | Specifies if PowerShell ScriptBlockLogging is enabled |
| BiosManufacturer | String| BIOS information (e.g., `Phoenix Technologies LTD`)|
| BiosName |String | BIOS information (e.g., `PhoenixBIOS 4.0 Release 6.0 `)|
| BiosVersion |String | BIOS information (e.g., `INTEL - 6040000`)|
| BiosSerial | String|  BIOS information |
| AutoAdminLogon | Boolean| Specified if autologon in context of admin user is allowed (e.g., `True`)|
| ForceAutoLogon | Boolean| if specified system will automatically login again (e.g., `True`)|
| DefaultPassword |String | if not empty the clear text pw was present on client, value is stored encrypted in db |
| DefaultUserName | String| Name of user account used for autologon |
| DefaultDomain | String| Name of the domain of the user account used for autologon |
| FwProfileDomain | Boolean| Specifies if firewall is enabeled for profile "domain" |
| FwProfilePrivate | Boolean| Specifies if firewall is enabeled for profile "private" |
| FwProfilePublic | Boolean| Specifies if firewall is enabeled for profile "public" |
| AcceptTrustedPublisherCerts |String | WSUS setting |
| DisableWindowsUpdateAccess |String | WSUS setting |
| ElevateNonAdmins |String | WSUS setting |
| TargetGroup |String | WSUS setting |
| TargetGroupEnabled |String | WSUS setting |
| WUServer |String | WSUS setting (e.g., `http://myserver.local:8530`)|
| WUStatusServer |String | WSUS setting |
| SMBv1Enabled |Boolean | `True` if SMBv1 is enabled else `False`|
| SMBv2Enabled |Boolean | `True` if SMBv2 is enabled else `False`|
| SMBEncryptData |Boolean | `True` if encryption for SMB is enabled else `False`|
| SMBEnableSecuritySignature | Boolean| `True` if signing for SMB is enabled |
| SMBRequireSecuritySignature |Boolean | `True` if signing for SMB is required |
| WSHTrustPolicy |String | Trust policy for WSH |
| WSHEnabled | Boolean| Specifies if WSH is enabled |
| WSHRemote |Boolean | Specifies if WSH remote is enabled |
| PSInstalledVersions | list | list of [PSInstalledVersions objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#psinstalledversions-object) |
| Hotfixes | list | list of [Hotfix objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#hotfix-object) |
| DefenderStatus | list | list of [DefenderStatus objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#defenderstatus-object) |
| DefenderSettings | list | list of [DefenderSetting objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#defendersetting-object) |
| Printers | list | list of [Printer objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#printer-object) |
| NetAdapters |list | list of [NetAdapter objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#netadapter-object) |
| NetIPAddresses |list | list of [NetIPAddresses objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#netipaddress-object) |
| Services|list | list of [Service objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#service-object) |
| Users |list | list of [User objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#user-object) |
| Groups |list | list of [Group objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#group-object) |
| Shares |list | list of [Share objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#share-object) |
| Products |list | list of [Product objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#product-object) |
| ConfigChecks |list | list of [ConfigCheck objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#configcheck-object) |
| RegistryChecks |list | list of [RegistryCheck objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#registrycheck-object) |
| FileExistChecks |list | list of [FileExistCheck objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#fileexistcheck-object) |
| PathACLChecks |list | list of [PathACLCheck objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#pathaclcheck-object) |
| Routes |list | list of [Route objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#route-object) |
| NTPSettings  |list | list of [NTP objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#ntp-object) |


**Example**:
```
{% if hosts %}

{% for h in hosts %}
{{ h.Hostname  }} / {{ h.SystemGroup  }} / {{ h.Location  }} / {{ h.OSName  }}
{% endfor %}

{% endif %}

```


# PSInstalledVersions object

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| PSVersion     | String | The Windows PowerShell version number | 
| PSCompatibleVersion | String | Versions of Windows PowerShell that are compatible with the current version (e.g., `1.0, 2.0`) | 
| PSPath | String | (e.g., `Microsoft.PowerShell.Core\Registry::HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\PowerShell\1\PowerShellEngine`) | 
| RuntimeVersion | String | The current Windows PowerShell version number (e.g., `v2.0.50727`) | 
| ConsoleHostModuleName | String | (e.g., `C:\Windows\System32\WindowsPowerShell\v1.0\Microsoft.PowerShell.ConsoleHost.dll`) | 
| Host_id | String | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 




# Hotfix object

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| HotfixId     | String | ID number of Hotfix (e.g., `KB4512578`) | 
| InstalledOn | DateTime | Date of installation (e.g., `2019-09-07 00:00:00.000000`) |  
| Description | String | Description of Hotfix (e.g., `Security Update` ) | 
| Host_id | String | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 
    

# DefenderStatus object
Status of Microsoft Defender (output of `Get-MpComputerStatus`).

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| AMEngineVersion | String | Version of the antimalware engine (e.g., `1.1.24090.11`) |
| AMProductVersion | String | Version of the antimalware product (e.g., `4.18.24090.11`) |
| AMServiceEnabled | Boolean | `True` if the antimalware service is enabled |
| AMServiceVersion | String | Version of the antimalware service |
| AntispywareEnabled | Boolean | `True` if antispyware protection is enabled |
| AntispywareSignatureLastUpdated | String | Date of the last antispyware signature update |
| AntispywareSignatureVersion | String | Version of the antispyware signatures |
| AntivirusEnabled | Boolean | `True` if antivirus protection is enabled |
| AntivirusSignatureLastUpdated | String | Date of the last antivirus signature update |
| AntivirusSignatureVersion | String | Version of the antivirus signatures |
| BehaviorMonitorEnabled | Boolean | `True` if behavior monitoring is enabled |
| IoavProtectionEnabled | Boolean | `True` if scanning of downloaded files and attachments (IOAV) is enabled |
| IsVirtualMachine | Boolean | `True` if the system is a virtual machine |
| NISEnabled | Boolean | `True` if the network inspection system (NIS) is enabled |
| NISEngineVersion | String | Version of the NIS engine |
| NISSignatureLastUpdated | String | Date of the last NIS signature update |
| NISSignatureVersion | String | Version of the NIS signatures |
| OnAccessProtectionEnabled | Boolean | `True` if on-access protection is enabled |
| RealTimeProtectionEnabled | Boolean | `True` if real-time protection is enabled |
| Host_id | Integer | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 

# DefenderSetting object
Settings of Microsoft Defender (output of `Get-MpPreference`).

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| DisableArchiveScanning | Boolean | `True` if scanning of archive files (e.g., `.zip`, `.cab`) is disabled |
| DisableAutoExclusions | Boolean | `True` if automatic exclusions (e.g., for server roles) is disabled |
| DisableBehaviorMonitoring | Boolean | `True` if behavior monitoring is disabled |
| DisableBlockAtFirstSeen | Boolean | `True` if Block at First Sight (cloud protection) is disabled |
| DisableCatchupFullScan | Boolean | `True` if catch-up full scans is disabled |
| DisableCatchupQuickScan | Boolean | `True` if catch-up quick scans is disabled |
| DisableEmailScanning | Boolean | `True` if scanning of e-mails / mailbox files is disabled |
| DisableIntrusionPreventionSystem | Boolean | `True` if network protection against exploitation of known vulnerabilities is disabled |
| DisableIOAVProtection | Boolean | `True` if scanning of downloaded files and attachments is disabled |
| DisableRealtimeMonitoring | Boolean | `True` if real-time protection is disabled |
| DisableRemovableDriveScanning | Boolean | `True` if scanning of removable drives during full scans is disabled |
| DisableRestorePoint | Boolean | `True` if creation of a restore point before cleaning is disabled |
| DisableScanningMappedNetworkDrivesForFullScan | Boolean | `True` if scanning of mapped network drives during full scans is disabled |
| DisableScanningNetworkFiles | Boolean | `True` if scanning of files on network shares is disabled |
| DisableScriptScanning | Boolean | `True` if scanning of scripts is disabled |
| EnableNetworkProtection | Integer | Network protection: `0` = disabled, `1` = enabled (block mode), `2` = audit mode |
| NetworkProtectionState | String | Label of `EnableNetworkProtection` (e.g., `Audit mode`). Read-only property, not stored in the database |
| ExclusionPath | String | Paths excluded from scanning, separated by spaces (e.g., `C:\Temp D:\Data`). Starts with `N/A` if the exclusions could not be read (missing permissions) |
| ExclusionProcess | String | Processes excluded from scanning, separated by spaces (e.g., `app.exe`). Starts with `N/A` if the exclusions could not be read |
| Host_id | Integer | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 


# NetAdapter object


| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| MacAddress    | String | ID number of Hotfix (e.g., `08-00-27-11-22-33`) | 
| Status | String | (e.g., `Up`) |
| Name | String | (e.g., `Ethernet`) |
| InterfaceDescription | String | (e.g., `Intel(R) PRO/1000 MT Desktop Adapter`) |
| Host_id | String | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 

# NetIPAddress object


| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| AddressFamily    | String | either `IPv6` or `IPv4` | 
| Prefix | String | (e.g., `16`) |
| IP | String | (e.g., `192.168.1.1`) |
| Type | String | (e.g., `Unicast`) |
| InterfaceAlias | String | (e.g., `Ethernet`) |
| Host_id | String | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 
    

# Printer object

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Name | String | Name of the printer (e.g., `Microsoft Print to PDF`) |
| Type | String | Type of the printer (e.g., `Local`, `Connection`) |
| DriverName | String | Name of the printer driver (e.g., `Microsoft Print To PDF`) |
| ShareName | String | Name of the share if the printer is shared |
| PortName | String | Name of the port (e.g., `PORTPROMPT:`, `192.168.1.20`) |
| Shared | String | `True` if the printer is shared |
| Published | String | `True` if the printer is published in Active Directory |
| Host_id | Integer | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 




# Service object 

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Caption    | String | (e.g., `DHCP Client`) | 
| Description | String | (e.g., ``) | 
| Name | String | Name of service (e.g., `Dhcp`) | 
| StartMode | String | (e.g., `Auto`) | 
| PathName | String | (e.g., `C:\Windows\system32\svchost.exe -k LocalServiceNetworkRestricted -p`) |
| Started | String | Specifies is service has been started / is running (e.g., `True`) |
| StartName | String | User context in which service is running (e.g., `LocalSystem`) |
| SystemName | String | Hostname (e.g., `HMI1`) |
| DisplayName | String | (e.g., `DHCP Client`) |
| AcceptStop | String | (e.g., `True`) |
| AcceptPause | String | (e.g., `True`) |
| ProcessId | String | (e.g., `1148`) |
| DelayedAutoStart | String | (e.g., `False`) |
| BinaryPermissionsStr | String | (e.g., SNIP: `DhcpNT AUTHORITY\SYSTEM AllowReadAndExecute, Synchronize `)| 
| BinaryPermissions | list | list of [ServiceACL objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#serviceacl-object) that specify the user permissions on the service binary |
| Host_id | String | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 


# ServiceACL object 
Used to store binary permissions per service and user. 

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Name    | String | e.g., `TimeBrokerSvc` | 
| AccountName | String | (e.g., `BUILTIN\Administrators`) |
| AccessControlType | String | (e.g., `Allow`) |
| AccessRight | String | (e.g., `ReadAndExecute, Synchronize`) |
| Service_id | String | foreign Key for Service object | 
| Service | String | reference to [Service object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#service-object) | 


# User object


| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| AccountType    | String | Type of account (e.g., `512` = Normal account) | 
| Domain | String | Name of the Windows domain to which a user account belongs (e.g., `HMI1`) |
| Name | String | Name of the Windows user account (e.g., `Administrator`) |
| Disabled | Boolean | `True` if account is disabled, `False` if account is enabled |
| LocalAccount | Boolean | `True` if account is a local account , `False` if account is a domain account |
| Description | String | Description of the account. (e.g., `Built-in account for administering the computer/domain`) |
| SID | String | Security identifier (SID) for this account (e.g., `S-1-5-21-3151222824-1539154797-3285116316-500`) |
| Lockout | Boolean | If true, the user account is locked out of the Windows operating system. |
| PasswordRequired | Boolean | If true, a password is required on a Windows user account. If false, this account does not require a password.|
| Host_id | String | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 


# Group object


| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Name    | String | Name of the Windows group account on the domain  (e.g., `Server Operators`) | 
| Caption    | String | A short textual description of the object (e.g., `DC\Server Operators`) | 
| Description | String | A textual description of the object (e.g., `Members can administer domain servers`) |
| SID | String | Security identifier (SID) for this account (e.g., `S-1-5-32-549`) |
| LocalAccount | String |  `True` if account is a local account , `False` if account is a domain account |
| Members | list | list of [GroupMember objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#groupmember-object) |
| Host_id | String | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 

# GroupMember object
    

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Name | String | Name of the Windows user account (e.g., `Authenticated Users`) |
| Caption | String | A short textual description of the object (e.g., `DC\Authenticated Users`) |
| Domain | String | Name of the Windows domain to which a user account belongs (e.g., `DC`) |
| SID | String | Security identifier (SID) for this account (e.g., `S-1-5-11`) |
| AccountType    | String | Type of account (e.g., `None`, `512` = Normal account) | 
| Group_id | String | foreign Key for Group object | 
| Group | String | reference to [Group object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#group-object) | 


# Share object

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Name | String | Name of the share (e.g., ``) |
| Path | String | Windows Path the service is installed to  (e.g., ``) |
| Description | String | Name of the Windows domain to which a user account belongs (e.g., `DC`) |
| NTFSPermissions | list | list of ACLs on file system (NTFS). see [ShareACLNTFS object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#shareaclntfs-object) | 
| SharePermissions    | list | list of ACLs / share permissions. see [ShareACL object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#shareacl-object) | 
| Host_id | Integer | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 

# ShareACL Object

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Name | String | Name of the share (e.g., `SYSVOL`) |
| ScopeName | String | Name of the share (e.g., `*`) |
| AccountName | String | Name of user account (e.g., `BUILTIN\Administrators`) |
| AccessControlType | String | Type of permission (e.g., `Allow`) |
| AccessRight | String | Access right granted (e.g., `Full`. `Read`, `Change`) |
| Share_id | Integer | foreign Key for Share object | 
| Share | String | reference to [Share object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#share-object) |

# ShareACLNTFS Object

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Name | String | Name of the share (e.g., `BATCH`) |
| AccountName | String | Name of user account (e.g., `HMI1\SIMATIC BATCH`) |
| AccessControlType | String | Type of permission (e.g., `Allow`) |
| AccessRight | String | Access right granted (e.g., `FullControl`) |
| Share_id | Integer | foreign Key for Share object | 
| Share | String | reference to [Share object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#share-object) |

# Product object

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Caption | String | Name of the share (e.g., `Java 8 Update 152`) |
| InstallDate | String | date of installation (e.g., `20191230`) |
| Description | String | Description of product (e.g., `Java 8 Update 152`) |
| Vendor | String | Vendor of product (e.g., `Oracle Corporation`) |
| Name | String | Name of Product (e.g., `Java 8 Update 152`) |
| Version | String | Version number of product (e.g., `8.0.1520.16`) |
| InstallLocation | String | Windows Path the product is installed to  (e.g., `D:\Program Files (x86)\Java\jre1.8.0_152\`) |
| Host_id | Integer | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 


# ConfigCheck object
Table for manually added results of config checks done in PowerShell script. 

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Name | String | Name of the config check (e.g., `PSv2Installed` )|
| Component | String | Name of the component the check has tested (e.g., `PS` )|
| Method | String | Method used to perform tests (e.g., `Registry` )|
| Key | String | Tested key / identifier (e.g., `HKLM:\SOFTWARE\Microsoft\PowerShell\1\PowerShellEngine\PowerShellVersion` )|
| Value | String | current value (e.g., `2.0` )|
| Result | String | Result of test (e.g., `Installed` )|
| Message | String | Message that was added via PowerShell script (e.g., `PS Version 2.0 installed` )|
| Host_id | Integer | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 

# RegistryCheck object
Results of the registry checks defined in the collector script.

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Name | String | Name of the check |
| Category | String | Category of the check (e.g., `Hardening`) |
| Description | String | Description of the check |
| Tags | String | Tags of the check (e.g., `LSA, Credentials`) |
| Path | String | Registry path (e.g., `HKLM:\SYSTEM\CurrentControlSet\Control\Lsa`) |
| Key | String | Name of the registry value (e.g., `RunAsPPL`) |
| Expected | String | Expected value (e.g., `1`) |
| KeyExists | Boolean | `True` if the registry value exists |
| ValueMatch | Boolean | `True` if the current value matches the expected value |
| CurrentValue | String | Current value on the host |
| Host_id | Integer | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 

# FileExistCheck object
Results of the file checks defined in the collector script (does a file exist / does it have the expected hash).

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Name | String | Name of the check |
| File | String | Path of the file (e.g., `C:\Windows\System32\cmd.exe`) |
| ExpectedHASH | String | Expected hash of the file |
| FileExist | Boolean | `True` if the file exists |
| HashMatch | Boolean | `True` if the current hash matches the expected hash |
| HashChecked | Boolean | `True` if the hash was checked (an expected hash was defined and the file exists) |
| CurrentHash | String | Current hash of the file |
| Host_id | Integer | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 

# PathACLCheck object
Permissions (NTFS) of paths checked by the collector script.

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Path | String | Checked path (e.g., `C:\Program Files\App`) |
| ACLStr | String | All ACL entries as text, one line per entry (used for searching) |
| ACLs | list | list of [PathACL objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#pathacl-object) |
| Host_id | Integer | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 

# PathACL object
Single ACL entry of a [PathACLCheck object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#pathaclcheck-object).

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Name | String | Path the ACL entry belongs to (e.g., `C:\Program Files\App`) |
| AccountName | String | Name of the account (e.g., `BUILTIN\Users`) |
| AccessControlType | String | Type of permission (e.g., `Allow`, `Deny`) |
| AccessRight | String | Access right granted (e.g., `FullControl`, `Modify`, `ReadAndExecute`) |
| PathACLCheck_id | Integer | foreign Key for PathACLCheck object |
| PathACLCheck | String | reference to [PathACLCheck object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#pathaclcheck-object) |

# Route object
IP routes of the host (output of `Get-NetRoute`).

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| AddressFamily | String | Address family (e.g., `IPv4`, `IPv6`) |
| DestinationPrefix | String | Destination network (e.g., `0.0.0.0/0`, `192.168.1.0/24`) |
| InterfaceAlias | String | Name of the interface (e.g., `Ethernet0`) |
| NextHop | String | Next hop / gateway (e.g., `192.168.1.1`) |
| RouteMetric | String | Metric of the route (e.g., `256`) |
| IfIndex | Integer | Index of the interface |
| InterfaceMetric | Integer | Metric of the interface |
| IsStatic | Boolean | `True` if the route is static |
| AdminDistance | Integer | Administrative distance of the route |
| Host_id | Integer | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) |

# NTP object
Time synchronization settings of the host (W32Time).

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Server | String | Configured time server(s) (e.g., `time.windows.com,0x9`) |
| Type | String | Synchronization type (e.g., `NTP` = manual server, `NT5DS` = domain hierarchy) |
| UpdateInterval | Integer | Update interval of the time service |
| Host_id | Integer | foreign Key for Host object | 
| Host | String | reference to [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) | 
