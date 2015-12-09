#####Existing Importers
Currently there are the following importers available:
  * YahooImporter (Collects data from YahooWeather)
  * DWDImporter (Collects data from "Deutscher Wetter Dienst" for German weather stations)

#####Creating a new Importer
To create a new importer a few simple steps are needed:  

* First create a new maven project and add a dependency to the importer project.
```maven
<dependency>
  <groupId>de.fu-berlin.agdb</groupId>
  <artifactId>importer</artifactId>
  <version>0.1.0</version>
</dependency>
```
* Create your a class extending AWeatherImporter
```java
public abstract class NewImporter extends AWeatherImporter {

	protected abstract List<LocationWeatherData> getWeatherDataForLocations(List<LocationMetaData> locations);
	
	protected abstract long getServiceTimeout();
}
```
* implement the requiered methods  
```java protected abstract List<LocationWeatherData> getWeatherDataForLocations(List<LocationMetaData> locations);```  
This method gives a list of Location where weather data is requested for and wants a list of collected weather data. If the ```java LocationWeatherData``` class is missing any fields that should be filled do not hesitate to add them there won't be any problems with other importers.  
```java protected abstract long getServiceTimeout();```  
This method wants indicates how much time shall pass before your importer can be run again. This is important because not all sources provide data very often and some source have limitations on the amount of requests you can send in a specific amount of time.

* The created importer can be configured in the ImporterDatabase tool, if added correctly to it's claaspath.