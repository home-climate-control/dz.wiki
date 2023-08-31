## Upcoming Changes
[Issue #47](https://github.com/home-climate-control/dz/issues/47) has finally been fixed, along with massive lifecycle architecture changes. As a result, a fresh new YAML configuration is available, [with detailed documentation](https://github.com/home-climate-control/dz/blob/gh47/docs/index.md). [gh47 branch](https://github.com/home-climate-control/dz/tree/gh47) is about to be merged into [reactive](https://github.com/home-climate-control/dz/tree/reactive), then YAML becomes the official configuration language.

**IMPORTANT: see [[Imperative vs. Reactive Code Base|Imperative-vs.-Reactive-Code-Base]]**

---
# DZ3 Configuration Guide
For the crash course on DZ configuration, please refer to the official [DZ3 Configuration Guide](http://www.homeclimatecontrol.com/configuration-guide).

The same page contains the [DZ3 Scheduler Bootstrap Configuration Guide](http://www.homeclimatecontrol.com/configuration-guide) - please note, though, that this configuration describes the standalone scheduler configuration, not more advanced scheduler integrated with [Google Calendar](http://www.google.com/calendar/), which is described in main configuration guide.

# When in doubt, use Spring
If you feel gaps in above documents, you're probably right. Go take a look at the source code and apply common sense and [Spring IoC container](http://docs.spring.io/spring/docs/2.5.x/reference/beans.html) configuration guidelines, and you're likely to enable advanced functionality that is present, but not yet documented.

# Bits and Pieces

- [HOWTO: 1-Wire Sensors](https://github.com/home-climate-control/dz/wiki/HOWTO:-1-Wire-Sensors)
- [HOWTO: MQTT Sensors](https://github.com/home-climate-control/dz/wiki/HOWTO:-MQTT-Sensors)
- [HOWTO: XBee Sensors](https://github.com/home-climate-control/dz/wiki/HOWTO:-XBee-Sensors)
