## Upcoming Changes
[Issue #47](https://github.com/home-climate-control/dz/issues/47) has finally been fixed, along with massive lifecycle architecture changes. As a result, a fresh new YAML configuration is available, [with detailed documentation](https://github.com/home-climate-control/dz/blob/gh47/docs/index.md). [gh47 branch](https://github.com/home-climate-control/dz/tree/gh47) is about to be merged into [reactive](https://github.com/home-climate-control/dz/tree/reactive), then YAML becomes the official configuration language.

**IMPORTANT: see [[Imperative vs. Reactive Code Base|Imperative-vs.-Reactive-Code-Base]]**

---

## Before You Start

Configuration below pertains to sensors conforming to [DZ Edge Device](https://github.com/home-climate-control/dz/issues/113) specification. If you're just starting, you probably want to use the [[ESPHome|HOWTO: DZ to ESPHome integration]] or [[Home Assistant|HOWTO: DZ to Home Assistant integration]] integration instead. Also, take a look at [[MQTT: Useful Tools, Bits and Pieces|MQTT:-Useful-Tools,-Bits-and-Pieces]].

## Configuration

Configuring MQTT sensors is similar to other factory based configurations ([1-Wire](https://github.com/home-climate-control/dz/wiki/HOWTO:-1-Wire-Sensors) and [XBee](https://github.com/home-climate-control/dz/wiki/HOWTO:-XBee-Sensors)). Here's a working example:

```
<!-- MQTT Device Factory. You can have more than one if you have several brokers. -->
<bean id="mqtt-device-factory"
    class="net.sf.dz3.view.mqtt.v1.MqttDeviceFactory"
    destroy-method="powerOff">
    <!-- Broker host -->
    <constructor-arg index="0" value="mqt.broker.host" />
    <!-- Root topic - publish -->
    <constructor-arg index="1" value="/hcc/instance" />
    <!-- Root topic - subscribe -->
    <constructor-arg index="2" value="/hcc/sensor" />
</bean>

<bean id="mqtt_sensor-289E0279A201039B" factory-bean="mqtt-device-factory"
    factory-method="getSensor">
    <constructor-arg value="289E0279A201039B" />
</bean>
```

Below is the JSON that DZ expects. mandatory fields are `entity_type=sensor`, `name`, and
`signal`. DZ doesn't care about the topic as long as it is under
`${root-topic-subscribe}/` - it parses JSON for data.

```
{
    "device_id": "ESP8266-00621CC5",
    "entity_type": "sensor",
    "name": "289E0279A201039B",
    "signal": 23.87,
    "signature": "T289E0279A201039B"
}
```

## What's next?

You might want to explore [hcc-esp32](https://github.com/home-climate-control/hcc-esp32) if you're feeling adventurous. Or, rather, [[ESPHome|HOWTO: DZ to ESPHome integration]], or, as a last resort, [[Home Assistant|HOWTO: DZ to Home Assistant integration]] integrations.