# Introduction
The objective of the Weather data management project is to offer a set of services in order to :
* Collect Data sent from a Weather Station to WunderGround site
* Store the data in a local SQL dataBase
* Use collected Data for providing a set of Weather Metrics/Statistics 

# Context
2 Personal weather stations ( has been deployed in Villebon-Sur-Yvette (Fr, 91) and Béthune (Fr, 62).
* BRESSER Wifi HD Screen weather station with 7-in-1 professional sensor : [7003500](https://www.bresser.de/en/Weather-Time/BRESSER-WIFI-HD-TFT-Professional-Weather-Station-with-7-in-1-Sensor.html) 
![image](https://user-images.githubusercontent.com/39865282/229448696-96250928-512f-4770-852e-ef8fd55d3f63.png)

As there is no way to get data automatically in Bresser WS, the only way is to get it from an "intermediate" to whom Bresser is sending the Weather Data (Choosen Weather site is : Weather Underground ).
From Weather Underground, data sent by Bresser Weather Station, can be gather via an API, then stored on a local server in a DataBase and used to make desired Weather metrics.

# Architecture of the solution
## Architecture Schema
![image](https://user-images.githubusercontent.com/39865282/229475191-fc471a06-4f5c-4072-b68a-98ec237f0a66.png)


