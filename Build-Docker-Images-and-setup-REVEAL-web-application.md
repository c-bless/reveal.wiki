# Using REVEAL web application


## Building Docker Image and initial start

 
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

   ![](https://github.com/c-bless/reveal/wiki/images/make_run.png)
3. Create first user and import End of Life dates `make init-db`. This needs to be done in a second console window
   while images are running. (!!! Initial password for user admin is printed to stdout, make sure you note it ;) !!!)

   ![](https://github.com/c-bless/reveal/wiki/images/make-init-db.png)

4. Open [REVEAL web interface](https://localhost) using credentials displayed in previous step. (Password can be changed later in user profile page) 

   ![](https://github.com/c-bless/reveal/wiki/images/login.png)

** Known issues **
In some cases it could be that style sheet is not loaded properly (not yet figured out why it not properly copied to container). This could be fixed by running the build process again by running the following commands 

```
make stop
make clean
make build
```
 

**Ports reachable on docker containers:**

- 80: Nginx reverse proxy for webapp (http) -> redirect to port 443 (https)
- 443: Nginx reverse proxy for webapp (https)
- 8443: Nginx reverse proxy for webapi (https)


## Command Overview 

| Command     | Description                   |
| ------------- | :-----------------------------|
| make build    | Download AdminLTE / Bootstrap dependencies and Build Docker Images |
| make run      | Start docker images (DB, Web app, API, NGINX reverse Proxy) |
| make init-db  | Create first user and import End of Life dates | 
| make reset-admin | Reset admin password and API-Token |
| make clean | remove temporary files created in build phase (e.g., ADMINLTE dependencies) |
| make clear-data | Remove imported XML-Files and empty database (not the created accounts) |
