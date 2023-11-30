The integration of Victron2MQTT in HomeAssistant has changed fundamentally. SoftWareCrash and Jarnsen did a Discover together. This means that no entries are required in the configuration.yaml to create the sensors.

# Requirements:


**1. MQTT broker installed in HomeAssistant**

https://youtu.be/44vWgvT_wQc


**2. Victon2MQTT must be installed and MQTT configured.**

![image](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/a20f7c4e-f3c0-4eeb-bad2-d8fbbb7dca31)

**3. There must be data in the WebUI.**

![image](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/b34180dc-605f-4dc1-b107-424a5b1bc7e4)




# Integration in HomeAssistant:



**1. Check whether data is available in the WebUI!!**

![image](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/b34180dc-605f-4dc1-b107-424a5b1bc7e4)


**2.
**2. Go to Settings**

![image](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/1a44df59-47a2-4405-95d1-6e60d65fc1ff)


**3. Go to Configure and click HA Discovery on**

![image](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/a36ac157-e226-4cdd-b34c-b91bf7b742ea)


**4. Click Save settings, the ESP will do a reboot**

![image](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/892fb7ec-e652-49da-a933-d5eb38a1fe5a)
**3. Go to Configure and click HA Discovery on**

![image](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/a36ac157-e226-4cdd-b34c-b91bf7b742ea)


**4. Click Save settings, the ESP will do a reboot**

![image](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/892fb7ec-e652-49da-a933-d5eb38a1fe5a)

![image](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/b90a2862-f519-4f4d-b275-defad03a21f7)




# Display in HomeAssistant


**1. As a device in MQTT list**

![Screenshot 2023-09-07 082904](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/d5ca3e19-9c20-4f4a-9e06-e3e446a3db5d)



**2. The device itself**

![image](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/6ca7203b-5e23-49bd-87ab-6d318f8185eb)
![image](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/b2b53730-de63-42a5-9978-ee6d405f9c99)



**3. In the dashboard**

![image](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/1390ebcb-c7fc-4e1a-b3e2-eed5ead22c6e)
![image](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/0cb1f041-ab9a-4a68-8e51-2d92d38edcbe)

# If there no data in the dashboard, reboot Home Assistant!!!

thanks to @Jarnsen for the work!!!
