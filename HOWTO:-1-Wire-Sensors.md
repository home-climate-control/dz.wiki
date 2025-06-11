## Before you start

This page describes [legacy code](https://github.com/home-climate-control/dz/tree/last-imperative-maintenance). It might be a good idea to [jump here](https://github.com/home-climate-control/dz/tree/master/docs/configuration/index.md).

**IMPORTANT: see [[Current vs. Legacy Code Base]]**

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

<technical note: ported; will be deleted soon>