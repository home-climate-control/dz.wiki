**IMPORTANT: see [[Imperative vs. Reactive Code Base|Imperative-vs.-Reactive-Code-Base]]**

# Current Configuration Reference
Right now, the best reference is [reactive branch configuration guide](https://github.com/home-climate-control/dz/tree/reactive/docs/configuration/index.md). Eventually, it will be moved to [the root](https://github.com/home-climate-control/dz/docs/configuration/index.md), then this message (along with the rest of this article) will be gone.

> ***NOTE:*** Everything below the line is obsolete and is pertains to [last-imperative-maintenance](https://github.com/home-climate-control/dz/tree/last-imperative-maintenance) branch. See the note at the top of this page.

---

# Legacy

## DZ3 Configuration Guide
For the crash course on DZ configuration, please refer to the official [DZ3 Configuration Guide](http://www.homeclimatecontrol.com/configuration-guide).

The same page contains the [DZ3 Scheduler Bootstrap Configuration Guide](http://www.homeclimatecontrol.com/configuration-guide) - please note, though, that this configuration describes the standalone scheduler configuration, not more advanced scheduler integrated with [Google Calendar](http://www.google.com/calendar/), which is described in main configuration guide.

## When in doubt, use Spring
If you feel gaps in above documents, you're probably right. Go take a look at the source code and apply common sense and [Spring IoC container](http://docs.spring.io/spring/docs/2.5.x/reference/beans.html) configuration guidelines, and you're likely to enable advanced functionality that is present, but not yet documented.

## Bits and Pieces

- [HOWTO: 1-Wire Sensors](https://github.com/home-climate-control/dz/wiki/HOWTO:-1-Wire-Sensors)
- [HOWTO: MQTT Sensors](https://github.com/home-climate-control/dz/wiki/HOWTO:-MQTT-Sensors)
- [HOWTO: XBee Sensors](https://github.com/home-climate-control/dz/wiki/HOWTO:-XBee-Sensors)
