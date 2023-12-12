# Installation

Currently you will need

    Node Red for home assistant as well as the additional palette : node-red-contrib-hass


Installation : 

a. Add the sensors templates (Templates.txt) for your region into your configuration.yaml

b. Import the Node-Red Flows (SunSynk Gather.json) into Node Red

c. Configure the node-red-contrib-hass addon

Documentation : Documentation for that addon is here : https://flows.nodered.org/node/node-red-contrib-hass

Information of getting a long lived token is here : https://community.home-assistant.io/t/how-to-get-long-lived-access-token/162159

# Errors Seen When Implementing 

## 401 - Sensors not Updating

In the debug window there are messages with an error code 401. 

![image](https://user-images.githubusercontent.com/87119523/218646245-75114dea-4fdc-4578-b3d0-dce25908312c.png)

This is an invalid token in the additional palette loaded in node red

Follow the instructions here to get one : https://community.home-assistant.io/t/how-to-get-long-lived-access-token/162159

To apply it open one of these:
![image](https://user-images.githubusercontent.com/87119523/226719649-48721907-2418-44a2-bfe3-0da1f7c50ffd.png)


Click on 

![image](https://user-images.githubusercontent.com/87119523/218645778-884a839b-d2d7-4ab3-91d0-f42dfd7d8b11.png)

Put in long life token 

![image](https://user-images.githubusercontent.com/87119523/218645838-62b05bde-f985-4457-a2c5-36afa69aeda8.png)

and deploy

![image](https://user-images.githubusercontent.com/87119523/218646037-307de739-a71c-4872-92a7-c888c021cfe4.png)


## Checking if Node Red is Connecting to Home Assistant

![image](https://user-images.githubusercontent.com/87119523/227758400-a28792a7-36f6-4b89-afbb-30680fb6e9f3.png)

Click on the small arrow. Then click on "context data" option then click on refresh on global context

![image](https://user-images.githubusercontent.com/87119523/227758548-3dfc396b-130b-4196-a684-ed1cc0cc3c9d.png)

You should see the homeassistant.homeAssistant in the global context
If this is not there then then either there is a non default name ( In which case there is a change to be made ) or node red is not successfully connected to Home Assistant and seeing sensor data