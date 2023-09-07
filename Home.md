The integration of Victron2MQTT in HomeAssistant has changed fundamentally. SoftWareCrash and Jarnsen did a Discover together. This means that no entries are required in the configuration.yaml to create the sensors.

# Requirements:


**1. MQTT broker installed in HomeAssistant**

https://youtu.be/44vWgvT_wQc


**2. Victon2MQTT must be installed and configured.**

![Screenshot 2023-09-07 075022](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/1f66c7d1-dbbb-4d02-9ed4-1f4c0320ef77)


**3. There must be data in the WebUI.**

![Screenshot 2023-09-07 075352](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/043721fe-8582-4b6f-b0bd-2c1b6269d62c)




# Integration in HomeAssistant:



**1. Check whether data is available in the WebUI!!**

![Screenshot 2023-09-07 075352](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/043721fe-8582-4b6f-b0bd-2c1b6269d62c)



**2. Go to the address bar of the browser in WebUI and enter http://WebUI-IP/set?ha**

![Screenshot 2023-09-07 080804](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/238b1aef-4cef-4647-826c-79eb339895a5)
![Screenshot 2023-09-07 081056](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/8726577e-548b-4b60-a992-06eece8a26c2)




# Display in HomeAssistant


**1. As a device in MQTT list**

![Screenshot 2023-09-07 082904](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/d5ca3e19-9c20-4f4a-9e06-e3e446a3db5d)



**2. The device itself**

![Screenshot 2023-09-07 083039](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/fb6d1b2d-b08f-4e08-a3c6-0fb530753c70)



**3. In the dashboard**

![Screenshot 2023-09-07 083615](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/088c8a81-bc1c-4a4a-b103-45d3534bd173)
