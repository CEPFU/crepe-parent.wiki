# Introduction
The crepe-parent project combines several tools to provide a system where weather data, for a specific location, can be requested through a mobile device. Once a location is registered the backend will consider it in its next run.
The backend will search multiple sources for weather data. It collects forecasts, current data, and past data. The  user of the app has to decide which data he wants to see due to the fact that lots of data will be produced.

##Connection between frontend and backend
The frontend and the backend are connected in two different ways. The Backend gets the needed information for the data collection from the database and the frontend gets the result of the data collection through an event management engine called crepe.

##Database
The database simplified holds two different kinds of data. 
The first kind of data is location data. It is provided by the interested users and should be used for data collection.
The second kind of data is the collected data itself. This is saved because of replay and simulation reasons.

![The database design](https://rawgit.com/CEPFU/crepe-parent/master/documentation/er.svg)

##Frontend
TODO

##Middleware
[Look Here](https://github.com/CEPFU/crepe-parent/wiki/Middleware)

##Backend
[Look Here](https://github.com/CEPFU/crepe-parent/wiki/Backend)