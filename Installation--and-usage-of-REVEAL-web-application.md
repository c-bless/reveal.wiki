# Using REVEAL web application with Docker

 
The Makefile covers necessary steps for downloading of dependencies, creating Docker Images (with Postgres,
Python/Gunicorn and Nginx as Reverse Proxy) and setting up the application.

**Note:**
It is recommended to change db user passwords before building Docker images. Those can be found under:

- service/db/Dockerfile (Variable: POSTGRES_PASSWORD)
- service/web/webapp.env (password in connection string: DATABASE_URL)
- service/api/webapi.env (password in connection string: DATABASE_URL)

**Build and Setup**

1. Download AdminLTE / Bootstrap dependencies and Build Docker Images `make build`. *It is recommended to changes
   passwords in environment variables before this step.*
2. Run Docker Images `make run`
3. Create first user and import End of Life dates `make init-db`. This needs to be done in a second console window
   while images are running. (!!! Initial password for user admin is printed to stdout, make sure you note it ;) !!!)

**Ports reachable on docker containers:**

- 80: Nginx reverse proxy for webapp (http) -> redirect to port 443 (https)
- 443: Nginx reverse proxy for webapp (https)
- 8443: Nginx reverse proxy for webapi (https)



# Manual installation to run applications locally (Without Docker)

## Use download-dependencies.sh 

The base directory of the repository contains an installation file called *download-dependencies.sh*. This file will
download current version of 3rd-Party dependencies and copy required static files (e.g., of Admin-LTE) to local
directories.

## Manually install 3rd party dependencies

1. Download Admin-LTE (e.g., https://github.com/ColorlibHQ/AdminLTE/archive/refs/tags/v3.2.0.zip )
2. extract the zip file and copy *dist* and *plugins* folders to directory *reveal/web/static/*

## Install python dependencies ##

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

## Overview of CLI commands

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