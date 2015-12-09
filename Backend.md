The Backend consists of several tools. 
The most important parts are:
  * importer_database
  * importer_launcher

### importer_database
ImporterDatabase is a tool that provides some usefull functionalitys for the weather data import.
The following features exist currently:
1. Create database tables
2. Insert DWD-Station-Metadata
3. Save Data Collected by an ImporterLauncher into the database
4. Simulate an ImporterLauncher with previously collected data

#### Building
The easiest way to do this is to package the application with `mvn package` and then running `java -jar target/importer_database-*.jar`.

#### Usage
To run the programm you need to configure it with a properties file which can be found in the source. It should be pretty self explanatory.
After the file is configured after your wishes just run the ImporterDatabase.jar.

#### Note
* The database needs to be created before collection or replay
* The configured ImporterLauncher must be running before the collection tool can be started.

### importer_launcher
ImporterLauncher is a tool which collects weather data from several services and publishes them via network to interested applications.

#### Building
Since the importer loads the classes of the used importers through reflection they need to be in the classpath. The easiest way to do this is to package the application with `mvn package` and then running `java -jar target/importer-launcher-*.jar`.

#### Usage
To run the programm you need to configure it with a properties file which can be found in the source. It should be pretty self explanatory.
After the file is configured after your wishes just run the ImporterLauncher.jar.

#### Hint
* This programm needs a working database which can be created by using the ImporterDatabase tool.

#### Adding new importers
[Look here how to Add new Importers](https://github.com/CEPFU/crepe-parent/wiki/Importers)