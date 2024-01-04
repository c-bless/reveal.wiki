# Use download-dependencies.sh 

The base directory of the repository contains an installation file called *download-dependencies.sh*. This file will
download current version of 3rd-Party dependencies and copy required static files (e.g., of Admin-LTE) to local
directories.

# Manually install 3rd party dependencies

1. Download Admin-LTE (e.g., https://github.com/ColorlibHQ/AdminLTE/archive/refs/tags/v3.2.0.zip )
2. extract the zip file and copy *dist* and *plugins* folders to directory *reveal/web/static/*

# Install python dependencies

1. clone repository: `git clone https://github.com/c-bless/reveal.git`
2. create virtual environment for webapp and webapi (requirement.txt files can be found under 'services/api' and '
   services/web')

```
cd reveal
python -m venv venv
```

3. activate virtual environment `source venv\bin\activate`
4. install requirements (in folder *services/web* or *service/api*): `pip install -r requirements.txt`

## Import End-Of-Life Dates ##

from cmd in folder 'update-data'

```
flask import eol ../update-data/win-support-dates.csv

```

## Starting REVEAL web application

Before Running the web application or API you need to set the FLASK_APP environment variable to the corresponding app.

- For Webapp: `FLASK_APP=reveal.app:app`
- For Webapi: `FLASK_APP=reveal.api:app`

```
flask run
```

or in debug mode

```
flask --debug run
```

if you want to run both applications you need to specify a different port for one application:

```
flask run --port 8001
```

or in debug mode

```
flask --debug run --port 8001
```

# Overview of CLI commands

**User Management:**

- Create user (initial password will be printed to stdout): `flask user create <USERNAME>`
- List user accounts (name/UUID): `flask user list`
- Reset user password and API-Token: `flask user reset <USERNAME>`
- Delete user accounts: `flask user delete <USERNAME>`

**Imported data:**

- Clear imported data (hosts, domains, etc.). This will keep login user: `flask db clear`
- Import all files within a given directory: `flask import dir <DIR>`
- Import result from collector script: `flask import file <DIR>`
- Import all files within a given directory: `flask import dir <DIR>`