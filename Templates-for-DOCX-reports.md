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
For reports generating a list of hosts a "HostReport" template could be used. Beside the `report` object a list of `hosts` is injected.

## Storage Location 
Report templates of this type must be stored under: `data-directories/reports/templates/reports/HostReports/`

## Description of Host object
A host object has a large amount of attributes as well as lists of referenced objects that could be accessed. The following attributes are directly accessible: 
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
* Label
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
For reports generating a list of groups a "GroupReport" template could be used. Beside the `report` object a list of `groups` is injected.

## Storage Location 
Report templates of this type must be stored under: `data-directories/reports/templates/reports/GroupReports/`

## Description of Group object
A group object has the following attributes that are directly accessible: 
 
* id
* Name
* Caption
* Description
* SID
* LocalAccount
* Members
* Host_id (referenced Host)
* Host (referenced Host, see Host object for accessible attributes)

**Example**:
```
{% if groups %}

{% for g in groups %}
{{ g.Name  }} / {{ g.SID  }} / {{ g.Host.Hostname  }}
{% endfor %}

{% endif %}

```

# RegistryCheckDictReport 
TODO 

# ServiceReports 
TODO 

# ServiceACLReports 
TODO 

