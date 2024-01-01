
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
| PSInstalledVersions | list | list of PSInstalledVersions objects |
| Hotfixes | list | list of [Hotfix objects]((https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) |
| DefenderSettings | list | list of DefenderSetting objects |
| - | - |List fields with referenced objects | 
| Printers | list | list of [Printer objects](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) |
| NetAdapters | | |
| NetIPAddresses | | |
| Services | | |
| Users | | |
| Groups | | |
| Shares | | |
| Products | | |
| ConfigChecks | | |
| RegistryChecks | | |
| FileExistChecks | | |
| PathACLChecks | | |
| Routes | | |
| NTP  | | |


**Example**:
```
{% if hosts %}

{% for h in hosts %}
{{ h.Hostname  }} / {{ h.SystemGroup  }} / {{ h.Location  }} / {{ h.OSName  }}
{% endfor %}

{% endif %}

```


# PSInstalledVersions object
# Hotfix object
# NetAdapter object
# NetIPAddress object
# Printer object
# Service object 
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