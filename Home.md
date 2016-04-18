# Introduction
The crepe-parent project combines several tools to provide a system where weather data, for a specific location, can be requested through a mobile device. Once a location is registered the backend will consider it in its next run.
The backend will search multiple sources for weather data. It collects forecasts, current data, and past data. The  user of the app has to decide which data he wants to see due to the fact that lots of data will be produced.

## Connection Between Front End And Back End
The front end and the back end are connected in two different ways. The back end gets the needed information for the data collection from the database and the front end gets the result of the data collection through an event management engine called crepe.

## Database
The database simplified holds two different kinds of data.
The first kind of data is location data. It is provided by the interested users and should be used for data collection. There is also a sample set of location data collected from the [DWD](http://www.dwd.de/).
The second kind of data is the collected weather data, which saved for replay and simulation purposes.

![The database design](https://rawgit.com/CEPFU/crepe-parent/master/documentation/er.svg)

## Front End
The front end currently consists of a mobile app developed using the [Ionic](http://ionicframework.com/) framework which connects to a REST end point. The app allows the user to create profiles in which she can specify a location she wants to receive weather updates for. These updates can be limited by specifying, for example, a temparature range the user is interested in. You can read more about the front end [[here|Ionic-Front-End]].

## REST End Point
The REST end point provides an API that allows a front end to connect to (1) the database containing the location metadata and (2) the middleware (the event processing system).

## Middleware
The middleware is an event management engine developed in an earlier project. Its purpose is to get events from different sources and filter them by specified criteria.
In this case the sources are the weather importers that collect weather data from several services.
the filtering criteria is provided by the end user who just wants to see a small part of the collected data because he can't be interested in everything that is collected.

## Back End
[Look Here](https://github.com/CEPFU/crepe-parent/wiki/Backend)
