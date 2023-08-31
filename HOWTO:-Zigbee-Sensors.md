## Upcoming Changes
[Issue #47](https://github.com/home-climate-control/dz/issues/47) has finally been fixed, along with massive lifecycle architecture changes. As a result, a fresh new YAML configuration is available, [with detailed documentation](https://github.com/home-climate-control/dz/blob/gh47/docs/index.md). [gh47 branch](https://github.com/home-climate-control/dz/tree/gh47) is about to be merged into [reactive](https://github.com/home-climate-control/dz/tree/reactive), then YAML becomes the official configuration language.

**IMPORTANT: see [[Imperative vs. Reactive Code Base|Imperative-vs.-Reactive-Code-Base]]**

---


## Prerequisites

- Working [Zigbee2MQTT](https://www.zigbee2mqtt.io/) installation
- [SONOFF SNZB-02](https://sonoff.tech/product/gateway-amd-sensors/snzb-02/) sensors (no others are supported at the moment; [drop a note to the forum](https://groups.google.com/group/home-climate-control) if you want yours supported)

## Configuration

Configuring MQTT sensors is similar to other factory based configurations ([1-Wire](https://github.com/home-climate-control/dz/wiki/HOWTO:-1-Wire-Sensors), [ESPHome](https://github.com/home-climate-control/dz/wiki/HOWTO:-DZ-to-ESPHome-integration) and [XBee](https://github.com/home-climate-control/dz/wiki/HOWTO:-XBee-Sensors)). Here's a working example:

```
<!-- MQTT Device Factory. You can have more than one if you have several brokers. -->
  <!-- Zigbee2MQTT Device Factory -->
  <bean id="z2m-device-factory-mqtt-zigbee" class="net.sf.dz3.view.mqtt.v1.SNZB02DeviceFactory" destroy-method="powerOff">
    <!-- Broker host -->
    <constructor-arg index="0" value="mqtt-zigbee"/>
    <!-- Root topic - publish -->
    <constructor-arg index="1" value="zigbee2mqtt"/>
    <!-- Root topic - subscribe -->
    <constructor-arg index="2" value="zigbee2mqtt"/>
</bean>
<bean id="z2m_sensor-kitchen" factory-bean="z2m-device-factory-mqtt-zigbee" factory-method="getSensor">
    <constructor-arg value="SNZB-02-03-kitchen"/>
 </bean>

<bean id="mqtt_sensor-289E0279A201039B" factory-bean="mqtt-device-factory"
    factory-method="getSensor">
    <constructor-arg value="289E0279A201039B" />
</bean>
```

That's all it takes.