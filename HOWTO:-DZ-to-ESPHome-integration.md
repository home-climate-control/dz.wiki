## Prerequisites

- Working [ESPHome](https://esphome.io/) installation;
- Probably at least some sensors:
  - https://www.esphome.io/components/sensor/;
  - https://www.esphome.io/components/sensor/dallas.html - 1-Wire is still the best bang for the buck.

## The Home Assistant Way

ESPHome is well integrated with [Home Assistant](https://www.home-assistant.io/). If you do already use Home Assistant, you might find [[HOWTO: DZ to Home Assistant integration]] the most convenient route.

## The Direct Way

### Step 1. Configure ESPHome [MQTT Client Component](https://www.esphome.io/components/mqtt.html).
### Step 2. Configure sensors to send JSON payload over MQTT.

Here's a working example:

```
sensor:
  - platform: dallas
    address: 0xBC0000027CA43928
    id: BC0000027CA43928
    resolution: 12
    accuracy_decimals: 4
    name: "test drive A"
    on_value:
        then:
            - mqtt.publish_json:
                topic: /hcc/sensor
                payload:
                    root["entity_type"] = "sensor";
                    root["name"] = "BC0000027CA43928";
                    root["signature"] = "TBC0000027CA43928";
                    root["signal"] = id(BC0000027CA43928).state;
                    root["device_id"] = "ESP8266-00E40CD";
```
