## Upcoming Changes
[Issue #47](https://github.com/home-climate-control/dz/issues/47) has finally been fixed, along with massive lifecycle architecture changes. As a result, a fresh new YAML configuration is available, [with detailed documentation](https://github.com/home-climate-control/dz/blob/gh47/docs/index.md). [gh47 branch](https://github.com/home-climate-control/dz/tree/gh47) is about to be merged into [reactive](https://github.com/home-climate-control/dz/tree/reactive), then YAML becomes the official configuration language.

**IMPORTANT: see [[Imperative vs. Reactive Code Base|Imperative-vs.-Reactive-Code-Base]]**

---

**Before you start:** [[MQTT: Useful Tools, Bits and Pieces|MQTT:-Useful-Tools,-Bits-and-Pieces]]

MQTT configuration is similar to other DZ data sinks (Swing Console, JMX, HttpConnector, [InfluxDB](https://github.com/home-climate-control/dz/wiki/HOWTO:-DZ-as-InfluxDB-Data-Source), data loggers) - all you need to do is to add the connector bean to the configuration, and throw in the references to entities you want to publish status of via MQTT. Here's a working example:

```
<!-- MQTT Connector -->
<bean id="mqtt-connector"
      class="net.sf.dz3.view.mqtt.v1.MqttConnector"
      init-method="activate">
    <!-- Broker host -->
    <constructor-arg index="0" value="${your_mqtt_broker_host}" />
    <!-- Root topic - publish -->
    <constructor-arg index="1" value="${your_dz_instance_name}" />
    <!-- Root topic - subscribe -->
    <constructor-arg index="2" value="${subscribe_topic}" />
    <!-- Reported entities -->
    <constructor-arg index="3" type="java.util.Set">
        <set>
            <!-- Throw anything you want in here, if it is not supported,
                 it will log a warning. And you want it supported,
                 send a message to the forum, it's likely trivial to add -->
                <ref bean="temperature_sensor-temp1" />
                <ref bean="temperature_sensor-temp2" />
                <ref bean="thermostat-temp1" />
                <ref bean="thermostat-temp2" />
                <ref bean="zone_controller-cpu" />
                <ref bean="hvac_controller-server-room" />
            </set>
        </constructor-arg>
    </bean> 
```

This would publish the status of all included entities into MQTT topics rooted at `${your_dz_instance_name}`.

It would be a good idea to form `${your_dz_instance_name}` in a hierarchical way to allow topic filtering, and integrating multiple DZ instances with the same MQTT broker. `/hcc/$instance/` works just fine.

`${subscribe_topic}` has no special restrictions (other that it can't be the same as `${your_dz_instance_name}` - DZ will fast fail if it is), but it would also be a good idea to follow the same naming conventions.

## What's next?

You might want to explore [DZ to Home Assistant integration](https://github.com/home-climate-control/dz/wiki/HOWTO:-DZ-to-Home-Assistant-integration), and [HOWTO: MQTT Sensors](https://github.com/home-climate-control/dz/wiki/HOWTO:-MQTT-Sensors).