---

# Introduction

Your average thermostat rarely, if ever, gives you fine tuning options (except maybe [hysteresis](http://diy-zoning.blogspot.com/2007/07/rite-temp-gpmg8085c-informal-review.html)). DZ thermostat is based on a [PID controller](http://en.wikipedia.org/wiki/PID_controller) with [windup](http://en.wikipedia.org/wiki/Integral_windup) protection.

PID controller tuning is not as simple as it may seem ([ google it up](http://www.google.com/search?q=PID+controller+tuning) if you doubt). Whereas DZ PID controller can be tuned up according to classical PID tuning tutorials, there are some concepts understandable to non-geeks.

# PID Controller Configuration XML Tag

Looks like this (see [zone configuration](https://github.com/home-climate-control/dz/blob/master/docs/configuration/zones.md) for details):

```yaml
  zones:
    - id: &bedroom-master bedroom-master
      name: Master Bedroom
      controller:
        p: 0.7
        i: 0.000002
        limit: 1.1
      settings:
        setpoint: 25
```

# Heating vs Cooling

This one is simple.
 * For cooling, *both* `P` and `I` are positive.
 * For heating, *both* `P` and `I` are negative.

# Hysteresis, a.k.a. Temperature Swing

 * Decrease `P` to make the swing wider. This is good for your unit (less start/stops = longer unit life, higher runtime = higher efficiency), but bad for comfort.
 * Increase `P` to make the swing narrower. Bad for your unit, good for your comfort. Remember, though, **the price is high** - your unit life, and, even more importantly, your electric bill (due to less efficient operation (see [HVAC short cycling](http://www.google.com/search?q=hvac+short+cycling))).

# Size Does Matter

 * For small rooms, consider decreasing `P`. Yes, the swing will be wider, but you'll save some money on the bill.
 * For big rooms, consider increasing `P` if your HVAC unit runs too long.

# Fighting "Stale" Air

If your HVAC unit is stopped for extended periods of time (this happens mostly in mid-season, when ambient temperature is close to your setpoint), the air in your house starts feeling "stale". To avoid this, increase `I`. Be careful with this value - make sure you have saturation limit set to something other than zero, and PID signal graphs enabled so you can diagnose a problem should you accidentally remove a few extra zeros from the `I` value.

# Magnitude of change

 * Sane values of `P` seem to lie between 0.25 and 10
 * Start with default value for `I` (above) and multiply or divide it by 10 to get the next candidate for consideration. Did I mention **be careful**? Also, [having the telemetry enabled](https://github.com/home-climate-control/dz/tree/master/docs/configuration/influx.md) simplifies things a lot, one picture is better than a thousand words.