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
Report templates of this type must be stored under: `data-directories/reports/templates/reports/HostReports/`. A basic template is already their but specific templates can be added to this folder. Those can be chosen when exporting a Report/Finding. 

## Object Type host
see [Host object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#host-object) for details description

**Example:**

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

see [Group object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#group-object) for details description


**Example:**:
```
{% if groups %}

{% for g in groups %}
{{ g.Name  }} / {{ g.SID  }} / {{ g.Host.Hostname  }}
{% endfor %}

{% endif %}

```

# RegistryCheckDictReport 
For reports generating a list of hosts a "RegistryCheckDictReport" template could be used. Beside the `report` object a list of `dicts` is injected. This  `dict` is of type `key:value`, where `key` is of type `string` and the `value` is a `list` of `RegistryCheck` objects. 

## Storage Location 
Report templates of this type must be stored under: `data-directories/reports/templates/reports/RegistryCheckDictReports/`. A basic template is already their but specific templates can be added to this folder. Those can be chosen when exporting a Report/Finding. 

## Object Type host
see [RegistryCheck object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#registrycheck-object) for details description

**Example:**

```
{% if hotkey_dict %}

{% for h in hotkey_dict %}
{{ h }}
{%tr for c in hotkey_dict[h] %}
{{ c.Host }} / {{ c.Host.SystemGroup }} / {{ c.Host.Location }}
{%tr endfor %}
{% endfor %}
{% endif %}
``` 

# ServiceReports 
For reports generating a list of groups a "ServiceReport" template could be used. Beside the `report` object a list of `services` is injected.

## Storage Location 
Report templates of this type must be stored under: `data-directories/reports/templates/reports/ServiceReports/`. A basic template is already their but specific templates can be added to this folder. Those can be chosen when exporting a Report/Finding. 

## Description of Group object

see [Service object](https://github.com/c-bless/reveal/wiki/Object-Types-imported-from-Sysinfo%E2%80%90Collector#service-object) for details description

 

**Example:** 

```
{% if services %}

Services:	
{%tr for s in services %}
{{ s.Name }}	{{ s.PathName }}
	{{ s.StartName }}
	{% for perm in s.BinaryPermissions %}
              {{ perm.AccountName }} / {{ perm.AccessControlType }} / {{ perm.AccessRight}}
        {% endfor %}
{%tr endfor %}

{% endif %}
```

# ServiceACLReports 
TODO 

