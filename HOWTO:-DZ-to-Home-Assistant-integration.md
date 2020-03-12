## Prerequisites
* [Configure DZ as an MQTT Publisher](https://github.com/home-climate-control/dz/wiki/HOWTO:-DZ-as-an-MQTT-Publisher);
* [MQTT](https://www.home-assistant.io/integrations/mqtt/) is enabled in Home Assistant (HASS hereinafter);
* [MQTT Eventstream](https://www.home-assistant.io/integrations/mqtt_eventstream) is enabled in HASS (`publish_topic` is mandatory, `subscribe_topic` is irrelevant);
* [MQTT Sensor](https://www.home-assistant.io/integrations/sensor.mqtt/) is enabled in HASS if all you need is to read DZ sensors;
* [MQTT HVAC](https://www.home-assistant.io/integrations/climate.mqtt) is enabled in HASS if you want to expose DZ's thermostats to HASS and allow HASS to control them.

## Making Home Assistant recognize DZ sensors

Add this block to `configuration.yaml`:
```
sensor:
  - platform: mqtt
    name: "Ambient"
    state_topic: "${your_dz_instance_name}/sensor/${sensor_name}"
    value_template: "{{ value_json.signal}}"
    unit_of_measurement: "°C"
```
- `${your_dz_instance_name}` is the same name you provided when you [configured DZ as an MQTT publisher](https://github.com/home-climate-control/dz/wiki/HOWTO:-DZ-as-an-MQTT-Publisher)
- `${sensor_name}` is the same value you provided as a sensor name in DZ configuration. You can confirm correct values if you point your MQTT client at all topics starting with `${your_dz_instance_name}`, you'll see them all there.
- `name` is optional, but desirable (if it is missing, HASS will show the sensor as simply "MQTT Sensor").
- `unit_of_measurement` is optional, but desirable (if it is missing, HASS will refuse to display the line graph).

After this is done, all you need to do is:
1. Restart HASS to re-read the configuration;
1. Invoke "Configure UI" at HASS `Overview` panel;
1. Click on the plus button;
1. Click on `sensor` entry;
1. Click on the `Entity` dropdown, which should already have the sensor.
Voila.
