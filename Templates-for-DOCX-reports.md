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
Report templates of this type must be stored under: `data-directories/reports/templates/reports/HostReports/`. A basic template is already their but specific templates can be added in this folder. Those can be chosen when exporting a Report/Finding. 

## Object Type host
see [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector) for details description

## Example

```
{% if hosts %}

{% for h in hosts %}
{{ h.Hostname  }} / {{ h.SystemGroup  }} / {{ h.Location  }} / {{ h.OSName  }}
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

