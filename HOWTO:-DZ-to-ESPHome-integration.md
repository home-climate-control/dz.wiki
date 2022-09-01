**IMPORTANT: see [[Imperative vs. Reactive Code Base|Imperative-vs.-Reactive-Code-Base]]**

## Prerequisites

- Working [ESPHome](https://esphome.io/) installation;
- Probably at least some sensors:
  - https://www.esphome.io/components/sensor/;
  - https://www.esphome.io/components/sensor/dallas.html - 1-Wire is still the best bang for the buck.

## The Home Assistant Way

ESPHome is well integrated with [Home Assistant](https://www.home-assistant.io/). If you do already use Home Assistant, you might find [[HOWTO: DZ to Home Assistant integration]] the most convenient route (thought it's not the lightest).

## The Direct Way

### Step 1. Configure ESPHome [MQTT Client Component](https://www.esphome.io/components/mqtt.html).
### Step 2. Configure sensors to send JSON payload over MQTT.

Here's a working example:

```
dallas:
  - pin: GPIO4
    update_interval: 5s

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
                topic: /hcc/sensor/BC0000027CA43928
                payload:
                    root["entity_type"] = "sensor";
                    root["name"] = "BC0000027CA43928";
                    root["signature"] = "TBC0000027CA43928";
                    root["signal"] = id(BC0000027CA43928).state;
                    root["device_id"] = "ESP8266-00E470CD";

mqtt:
  broker: [ip-address]
  topic_prefix: /esphome
  log_topic: /esphome-log/00E470CD

```
#### Notable details
- JSON entries DZ absolutely requires to recognize the payload as coming from a [DZ Edge Device](https://github.com/home-climate-control/dz/issues/113) are:
  - entity_type = sensor
  - name
  - signal
- The rest are optional, but DZ will be able to make more sense out of the payload if they are present.
- The name that gets passed to DZ is `root["name"]`, and not YAML `sensor/name` - that one goes to Home Assistant.
- You definitely want `accuracy_decimals: 4`, the default value of 1 will degrade DZ control quality.
- You definitely want `update_interval` to be more often than the default 60 seconds. 30 is fine, 10 is better, 5 is awesome.
- You don't need to worry about `expire_after`, DZ keeps track of sensor readings itself.
- See if you want any [sensor filters](https://www.esphome.io/components/sensor/index.html#sensor-filters) configured - you might, if you're using analog sensors, or need to calibrate your sensors.
- DZ doesn't care about the topic much; all you need to do is to make sure that `topic` provided us a subtopic of the topic DZ listens on.

### Step 3. Configure DZ to consume MQTT sensors.

Follow directions in [[HOWTO: MQTT Sensors]].