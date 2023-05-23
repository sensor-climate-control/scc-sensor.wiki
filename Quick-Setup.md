## Creating an Account
Navigate to the [web app](https://osuscc.azurewebsites.net/) and create an account

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/createAccount.png)

Once you have successfully created an account please login

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/createdLogin.png)

### Creating a Home
Then you can create a home

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/createAHome.png)

You will then be presented with a dashboard waiting to be populated with sensors 

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/dashboardBefore.png)

## Sensor Module Configuration
To connect these sensor modules, navigate to [sensor-climate-control/scc-sensor](https://github.com/sensor-climate-control/scc-sensor)

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/NavToSccSensor.png)

Navigate to [releases](https://github.com/sensor-climate-control/scc-sensor/releases) on the right and open assets then download the corresponding file to your OS

-if your OS is not listed simply clone the repository and run the following commands in the Sensor_Configuer_App directory

```sh
npm install
npm run start
```

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/navReleases.png)

Once you have downloaded the file run it and you will be prompted with this login page where you can use the same account credentials to login

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/LoginSensor.png)

You should then see the home that you created when creating your account

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/ChooseHome.png)

Select the home and then select which hardware configuration you need

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/ChooseHardware.png)

Plug in your sensor module then fill out the corresponding form 

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/httpForm.png)

Note: with docker containers please refer to the wiki to see how to set your IP

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/mqttForm.png)

Once you have submitted the form you should see the message below which tells you to navigate to a folder

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/formSubmit.png)

Once you have navigated to the folder you can run burn.sh note you may need to give permissions to run the script this can be done using chmod

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/downloadedFolder.png)

Once you have run the script it will prompt you to input the port in which the Arduino appears usually COM3

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/burnScript.png)

Now your sensor module is uploading data to either the server directly or to your docker container 

## Viewing Your Sensor Data
You can check on the [web app](https://osuscc.azurewebsites.net/) and you will see you have a new sensor in your dashboard

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/dashboardAfter.png)

You can then assign a window to the sensor, along with a cardinal direction which allows the app to recommend whether to open or close specific windows

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/windowSection.png)

This will influence the recommendations that can be seen on the dashboard

![](https://github.com/sensor-climate-control/scc-sensor/blob/main/wikiImages/recommendation.png)
 
