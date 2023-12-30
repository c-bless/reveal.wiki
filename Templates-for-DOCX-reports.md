The predefined reports available under "SYSTEM REVIEWS" -> "Reports"  could be used to export data into DOCX files based on a specific template. 

# General information 
Each function generating a report has a `report` object injected. The following fields are available: 
- name
- category
- tags
- description

**Example**:
```
{% if report %}

{{ report.name  }}
{{ report.category  }}
{{ report.tags  }}
{{ report.description  }}

{% endif %}

```

# HostReports 
For reports generating a list of hosts a "HostReport" template could be used. Beside the `report` object a list of `hosts` is injected. A host object has a large amount of attributes as well as lists of referenced objects that could be accessed. The following attributes are directly accessible: 
* id
* Hostname
* Domain
* DomainRole
* OSVersion
* OSBuildNumber
* OSName
* OSInstallDate
* OSProductType
* LogonServer
* TimeZone
* KeyboardLayout
* HyperVisorPresent
* DeviceGuardSmartStatus
* SystemGroup
* Location
* LastUpdate
* Whoami
* WhoamiIsAdmin
* PSVersion
* PS2Installed
* PSScriptBlockLogging
* BiosManufacturer
* BiosName
* BiosVersion
* BiosSerial
* AutoAdminLogon
* ForceAutoLogon
* DefaultPassword
* DefaultUserName
* DefaultDomain
* FwProfileDomain
* FwProfilePrivate
* FwProfilePublic
* AcceptTrustedPublisherCerts
* DisableWindowsUpdateAccess
* ElevateNonAdmins
* TargetGroup
* TargetGroupEnabled
* WUServer
* WUStatusServer
* SMBv1Enabled
* SMBv2Enabled
* SMBEncryptData
* SMBEnableSecuritySignature
* SMBRequireSecuritySignature
* WSHTrustPolicy
* WSHEnabled
* WSHRemote

**Example**:
```
{% if hosts %}

{% for h in hosts %}
{{ h.Hostname  }} / {{ h.SystemGroup  }} / {{ h.Location  }} / {{ h.OSName  }}
{% endfor %}

{% endif %}

```

Furthermore the following references exist which allow to iterate through those objects as well.

* PSInstalledVersions
* Hotfixes
* DefenderSettings
* Printers
* NetAdapters
* NetIPAddresses
* Services
* Users
* Groups
* Shares
* Products
* ConfigChecks
* RegistryChecks
* FileExistChecks
* PathACLChecks
* Routes

**Example**:
```
...
{% for hf in hosts.Hotfixes %}
{{ hf.HotfixId  }}
{{ hf.InstalledOn  }}
{{ hf.Description  }}
{% endfor %}

{% endif %}

```


# GroupReports 
TODO 

# RegistryCheckDictReport 
TODO 

# ServiceReports 
TODO 

# ServiceACLReports 
TODO 

