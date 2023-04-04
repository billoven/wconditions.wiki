# Introduction
The objective of the Weather data management project is to offer a set of services in order to :
* Collect Data sent from a Weather Station to WunderGround site
* Store the data in a local SQL dataBase
* Use collected Data for providing a set of Weather Metrics/Statistics 

# Context
2 Personal weather stations has been deployed in: Villebon-Sur-Yvette (Fr, 91) and Béthune (Fr, 62).
* BRESSER Wifi HD Screen weather station with 7-in-1 professional sensor : [7003500](https://www.bresser.de/en/Weather-Time/BRESSER-WIFI-HD-TFT-Professional-Weather-Station-with-7-in-1-Sensor.html) 
> ![image](https://user-images.githubusercontent.com/39865282/229448696-96250928-512f-4770-852e-ef8fd55d3f63.png)

As there is no way to get data automatically in Bresser WS, the only way is to get it from an "intermediary" to whom Bresser is sending the Weather Data (Choosen Weather site is : Weather Underground ).
From Weather Underground, data sent by Bresser Weather Station, can be gather via an API, then stored on a local server in a DataBase and used to make desired Weather metrics.

# Architecture of the solution
## Architecture Schema
![image](https://user-images.githubusercontent.com/39865282/229777743-5ef312c8-dd23-421e-ada4-f0472365504f.png)

## Bresser 7-in-1 Wifi weather station 7003500 model
This system can display the full weather information on the HD screen is ca^pable of uploading this weather data to various wheather servers than are accessed freely. It is composed of a **Wireless 7-in-1 multi-sensors** equipment and a display console. The display console and the multi-sensors weather equipment are communicating with a wireless connection at a frequency of 868 MHz.

The **Display console** is connected to Wifi router through a 2.4Ghz frequency for wifi standard 802.11 b/g/h ; it supports router security type: WPA/WPA2, OPEN, WEP. It has also a built-in WI-FI with AP mode function smart device, that allows any computer (Laptop, mobile phone) to connect for configuring Wifi router, firmware upgrade, weather server for uploading weather data.
A Station Id and a key is necessary from www.weatherunderground.com for uploading data.
Creation of an account has been done on wearterunderground site with refrencing the Bresser product to obtain a Station ID and keys.

## Weather Data in Weather Underground
www.wunderground.com is the Weather service choosen to host the Weather Data collected by Bresser WS. 
Device is referenced as : 
![image](https://user-images.githubusercontent.com/39865282/229774759-fa38508f-cdd8-4f36-8709-5a854174d3f4.png)
Wunderground server is acting as a Weather Data storage, Weather Metrics display and PWS data access through an API. 

In our case we will use the storage and API services for our need.
The "ID" and "Key" information are used on Bresser PWS to be able to upload data in Wunderground server.

Unfortunately, Wunderground.com does not offer unrestricted access to the data of a PWS. API Keys are basically limited in use as follows:
* A maximum of 1500 calls per day ( 1 request per mn x 24h = **1440** )
* A maximum of 30 calls per minute

![image](https://user-images.githubusercontent.com/39865282/229706285-2775c5b5-9f90-4d6e-8c1d-fc5138a201a3.png)

If the limit is exceeded, the Wunderground.com server returns obsolete or no data to myPWS. The limit can not be bypassed or deactivated.
The current consumption can be viewed in the Wunderground.com account under [API Keys >>> Show Usage](https://www.wunderground.com/member/api-keys).

## Intel Nuc local server
The intel Nuc local server is a mini-computer that offers a wide set of services in order to manage our way all our Weather data from our various Bresser weather stations.
Based on an Ubuntu distribution the machine is configured to offer : 
* A local webserver (based on Apache) hosting Weather metrics dashboard
* A mysql SQL Database for Weather data
* Local execution capabilities for all the "WeatherScripts" (Meteoscripts) object of this Github repository.
* Remote Mysql administration capabilities through web
* Grafana service for displaying various Weather metrics dashboards.
* External Secured Web services access 

# Solution Functionalities description
## Gather Weather conditions

## Sending Weather data to Wunderground

## Weather data storage in Wunderground

## Weather data collect from Wunderground with API

## Weather data transformation and Storage on local Nuc Server

## 
