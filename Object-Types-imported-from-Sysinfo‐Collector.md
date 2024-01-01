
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
| NTP  |list | list of [NTP objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#ntp-object) |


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
    

# DefenderSetting object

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



# Service object 

| Attribute     | Type     | Description                   |
| ------------- |:---------| :-----------------------------|
| id            | Integer | Primary Key | 
| Caption    | String | (e.g., `DHCP Client`) | 
| Description | String | (e.g., ``) | 
| Name | String | (e.g., `Dhcp`) | 
| StartMode | String | (e.g., `Auto`) | 
| PathName | String | (e.g., `C:\Windows\system32\svchost.exe -k LocalServiceNetworkRestricted -p`) |
| Started | String | (e.g., `True`) |
| StartName | String | (e.g., ``) |
| SystemName | String | (e.g., ``) |
| DisplayName | String | (e.g., `DHCP Client`) |
| Running | String | (e.g., ``) |
| AcceptStop | String | (e.g., `True`) |
| AcceptPause | String | (e.g., `True`) |
| ProcessId | String | (e.g., `1148`) |
| DelayedAutoStart | String | (e.g., `False`) |
| BinaryPermissionsStr | String | (e.g., SNIP: `DhcpNT AUTHORITY\SYSTEM AllowReadAndExecute, Synchronize `)| 


# User object
# Group object
# Share object
# Product object
# ConfigCheck object
# RegistryCheck object
# FileExistCheck object
# PathACLCheck object
# Route object
# NTP object