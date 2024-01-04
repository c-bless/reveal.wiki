# Data Collection via PowerShell 
In general, REVEAL offers two different ways of collecting data. The first use case is to collect information for system reviews and the second use case is to collect information from the local domain. In both cases, the scripts generate XML files that can be imported into the REVEAL web application. There they can be analyzed and data could be exported to other formats (e.g., Excel, Word). 

## Collecting data for system reviews (sysinfo-collector.ps1) 

Use collector script *sysinfo-collector.ps1* located in directory *collector-scripts*. The script has optional
parameters *SystemGroup*, *Location* and *Label* to specify additional information stored with the host. If parameters are not
set "N/A" is used for them. This script could be used on domain connected systems and standalone machines. 

**_What is the idea behind additional parameter?_**
Specifying additional parameter could be useful when analyzing results (e.g., report only hosts from specific system group). Each of them can be used as filter when performing reports or in search forms. 
* **SystemGroup:** This parameter could be used to assign a specific host to a system group. (e.g., MES, PCS7, "DeltaV utility plant" )
* **Location:** This parameter could be used to specify additional information about the physical location (e.g., "LAB A", "Packaging Area", "Room 123") 
* **Label:** Could be used to specify additional information like a local inventor number.


### Example usage of sysinfo-collector.ps1

Running data collection without any parameter: 

```
.\sysinfo-collector.ps1
```

Running data collection and specifying additional parameter as meta data for later analysis. 

```
.\sysinfo-collector.ps1 -Systemgroup PCS7 -Location "Production Area" -Label "e.g., Inventor number"
```

## Collecting data from local domain (Active Directory)

Information can be collected with one of the collector scripts. *domain-collector_full.ps1* collects most information
and could be used for smaller domains (already used on domain with approx. 1000 computer accounts and several hundred user accounts). It enumerates group memberships for all groups and selects more properties from computer objects.
*domain-collector_brief.ps1* is selecting less information on computer objects and enumerates only the memberships for
the groups "Domain Admins", "Enterprise Admins", "Schema Admins", "DNSAdmins".
*domain-collector-basic.ps1* is work in progress and selects information without Microsoft's AD-Module. Currently only a
few things are collected.

### Example usage of domain-collector scripts

Example (full group enumeration and more computer properties):

```
.\domain-collector_full.ps1
```

Example (enumeration of a few groups (e.g., domain admins) and less computer properties are collected):

```
.\domain-collector_brief.ps1
```

Example (first draft version, enumeration of AD infos with AD-Module, less information is collected):

```
.\domain-collector_basic.ps1
```

# Import Data into REVEAL

## Import Data via web interface (e.g., by using Docker images) ###

Files can be uploaded and imported via web interface:

1. Upload Files: *Data Import* -> *Upload Files* -> choose XML files to upload (results from collector scripts)
   ![](https://github.com/c-bless/reveal/wiki/images/upload-successful.png)
2. Import Files: *Data Import* -> *Import Files* -> Import Files one by one ("Actions" column) or all at once (button below table).
   ![](https://github.com/c-bless/reveal/wiki/images/uploaded_files.png)

## Manual import via FLASK command (without Docker) ###

Needs to be run from root directory of this repository and `FLASK_APP=reveal.app:app` must be set

Data can be imported via `flask import file <file>` or  `flask import dir <dir>`. The *import file* command can be used
to import data collected via *sysinfo-collector.ps1* or *domain-collector* scripts. The *import file* command can import
multiple outputs within a directory.

Example (import result from *sysinfo-collector.ps1*):

```
flask import file /path/to/SysInfo-Collector.xml
```

Example (import result from *domain-collector* scripts):

```
flask import file /path/to/Domain-Collector.xml
```

Example (import directory with results from collector scripts):

```
flask import dir /path/to/result/folder/
```