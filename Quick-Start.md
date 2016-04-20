# Introduction
This page aims to provide a short guide to get the system up and running.

# 1. What you'll need:
1. An [Apache Maven 3](https://maven.apache.org/download.cgi) installation
2. The Oracle JDK 8
3. [Docker](https://www.docker.com/)
4. The sources of all the modules:
    
```sh
git clone git@github.com:CEPFU/crepe-parent.git --recursive
```

# 2. Installing the modules
Since the modules are not in a public maven repository, we'll need to install the project into the local repository. This is done by issuing the following command from the root project directory:

```sh
mvn install
```

# 3. Starting the database:
In a shell, run the following command (if you are on OS X you will need to run this from a `boot2docker` shell):

```sh
docker run --rm -e POSTGRES_USER=ems -e POSTGRES_PASSWORD=ems -p 5432:5432 kaltsimon/ems-database:latest
```
This will download the latest version of the docker container for the database server.
If you are using `boot2docker` then you need to set the ip/port of the vm to localhost:

```sh
boot2docker ssh -L 0.0.0.0:5432:localhost:5432
```

If you are using `docker-machine` then use the following:

```sh
ssh -L 5432:localhost:5432 -i ~/.docker/machine/machines/<MACHINE>/id_rsa docker@$(docker-machine ip <MACHINE>)
```

# 4. Downloading the data:
1. Using a shell, go into the `importer-launcher` directory.
2. In the subfolder `target` there should already be a `jar`-file for the module. If there isn't, run `mvn package` to create it.
3. Run `java -jar target/importer-launcher-*.jar`
4. Keep this terminal window open.

# 5. Importing the data into the database:
In this step we will download and import the metadata for the weather stations into the database and also collect the weather data retrieved from the importer in step 4 and save it in the database.

1. Open a new shell in the `importer-database` directory.
2. In the file `importer-database.properties` check that the keys `insert_dwd_metadata` and `collect_data` are set to true
3. Run `mvn exec:java` to run the importer and keep the terminal window open.

# 6. Starting the REST back-end:
In this step we will start the REST back-end which connects the database and the event system to the front end.

1. Start a shell in the main directory and run:

    ```sh
mvn spring-boot:run -pl rest-endpoint
```

# 7. Testing the front end:
For this step you will need [Node.js](https://nodejs.org/) (Version 4!) and the CLI for the [Ionic Framework](http://ionicframework.com/getting-started/).

1. Start a shell and point it to the `ionic-front` directory.
2. Run `./run.sh`. This will download all necessary packages and finally open a browser with the app.
