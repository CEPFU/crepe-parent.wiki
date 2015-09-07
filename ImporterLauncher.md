# Introduction
ImporterLauncher is a tool which collects weather data from several services and publishs them via network to interested applications.

# Building
Since the importer loads the classes of the used importers through reflection they need to be in the classpath. The easiest way to do this is to package the application with `mvn package` and then running `java -jar target/importer-launcher-*.jar`.

# Usage
To run the programm you need to configure it with a properties file which can be found in the source. It should be pretty self explanatory.
After the file is configured after your wishes just run the ImporterLauncher.jar.

# Hint
* This programm needs a set of station meta data already created so you should create the database befor using the database (ImporterDatabase)