Displays GPS position and status, sensor data and networks (cellular and WiFi) in range

[<img alt="Get it on F-Droid" src="https://mvglasow.github.io/satstat/images/F-Droid-button_smaller.png">](https://f-droid.org/repository/browse/?fdid=com.vonglasow.michael.satstat)

<img alt="GPS view in SatStat" src="https://mvglasow.github.io/satstat/screenshots/satstat-gps.png" width="240px" />&nbsp;<img alt="Sensor view in SatStat" src="https://mvglasow.github.io/satstat/screenshots/satstat-sensors.png" width="240px" />&nbsp;<img alt="Sensor view in SatStat" src="https://mvglasow.github.io/satstat/screenshots/satstat-radio.png" width="240px" />
<br/>
<img alt="GPS without fix in SatStat" src="https://mvglasow.github.io/satstat/screenshots/satstat-search.png" width="240px" />&nbsp;<img alt="GPS fix in SatStat" src="https://mvglasow.github.io/satstat/screenshots/satstat-fix.png" width="240px" />

### Meaning of colors in the map view
Taken from https://github.com/mvglasow/satstat/issues/53 :
> In a nutshell, each color stands for a location provider.

> Red is GPS, though nowadays most devices also support GLONASS and/or Beidou. Those hybrid chips report all of these systems as extra GPS satellites, thus you get multiple systems under one provider.

> Blue is network. Again, Android has a single location provider for both wifi and cell location.

> If additional location providers are present on the system (which I have never seen in practice but the Android API allows for it), they will be assigned random colors.

> Gray markers are for stale locations, i.e. the last location we got from a provider which is currently not supplying any data. For example, if you enter a tunnel, the GPS marker will turn gray after a few seconds.

> BTW, the circle denotes accuracy: smaller circles mean better accuracy. In other words: your actual location is somewhere within the circle.