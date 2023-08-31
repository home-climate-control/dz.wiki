## Upcoming Changes
[Issue #47](https://github.com/home-climate-control/dz/issues/47) has finally been fixed, along with massive lifecycle architecture changes. As a result, a fresh new YAML configuration is available, [with detailed documentation](https://github.com/home-climate-control/dz/blob/gh47/docs/index.md). [gh47 branch](https://github.com/home-climate-control/dz/tree/gh47) is about to be merged into [reactive](https://github.com/home-climate-control/dz/tree/reactive), then YAML becomes the official configuration language.

**IMPORTANT: see [[Imperative vs. Reactive Code Base|Imperative-vs.-Reactive-Code-Base]]**

---

Configuring 1-Wire sensors is similar to other factory based configurations ([MQTT](https://github.com/home-climate-control/dz/wiki/HOWTO:-MQTT-Sensors) and [XBee](https://github.com/home-climate-control/dz/wiki/HOWTO:-XBee-Sensors)).

## Serial 1-Wire Adapter

Here's a working example:

```
<!-- 1-Wire Device Factory -->
<bean id="onewire_device_factory"
    class="net.sf.dz3.device.sensor.impl.onewire.OwapiDeviceFactory"
    init-method="start">
    <constructor-arg index="0" value="/dev/ttyUSB0" />
    <constructor-arg index="1" value="regular" />
</bean>

<bean id="temperature_sensor-C700000044867B28" factory-bean="onewire_device_factory"
    factory-method="getTemperatureSensor">
    <constructor-arg value="C700000044867B28" />
</bean>
```

## Raspberry Pi Native

Coming up. Stay tuned.