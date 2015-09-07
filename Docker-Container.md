# Introduction
The docker container (located under [docker-database](https://github.com/CEPFU/docker-database)) is intended to automate the setup of the database server used in the system.

# Usage
1. To start the database server, issue the following command (from a normal shell or from the `boot2docker` shell):
    
    ```sh
docker run --rm -e POSTGRES_USER=ems -e POSTGRES_PASSWORD=ems -p 5432:5432 kaltsimon/ems-database:latest
```
2. The database tables are automatically created. Then, the importers need to be run, see the wiki entries for [[Importer Database|ImporterDatabase]] and [[Importer Launcher|ImporterLauncher]] for details.