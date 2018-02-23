# Weather-Based Simulation Models
![Models](https://github.com/RNCan/WeatherBasedSimulationFramework/blob/master/doc/images/WBSModelsEng.jpg)

In BioSIM, models are independent applications or .dll that have no user interface and run without requiring interaction with the user and without output to the display. BioSIM executes each model run of a simulation task either by “spawning” the model’s executable file, or as a call to the model’s dll. In the simplest applications, the call to the model contains a single argument: the name of a parameter file that the model’s executable must open and read. 

BioSIM’s simulation model must be weather-driven. Model will receive any combinason of daily/hourly:
* minimum air temperature [°C]
* mean air temperature [°C]
* maximum air temperature [°C]
* precipitation [mm]
* dew point [°C]
* relative humidity [%]
* wind speed [km/h]
* wind direction [°]
* snowfall [mm of water]
* snow accumulation [mm of water]
* snow depth [cm]
* pressure [hPa]
* solar radiation [watt/m²]

Model must output a series (1, 2, ..., n) of lines containing an arbitrary number of output variables

