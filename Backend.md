The Backend consists of several tools. 
The most important parts are:
  * importer_database
  * importer_launcher

### importer_databse
ImporterDatabase is a tool that provides some usefull functionalitys for the weather data import.
The following features exist currently:
1. Create database tables
2. Insert DWD-Station-Metadata
3. Save Data Collected by an ImporterLauncher into the database
4. Simulate an ImporterLauncher with previously collected data

#### Usage

To run the programm you need to configure it with a properties file which can be found in the source. It should be pretty self explanatory.
After the file is configured after your wishes just run the ImporterDatabase.jar.

#### Note
* The database needs to be created before collection or replay
* The configured ImporterLauncher must be running before the collection tool can be started.

### importer_launcher
