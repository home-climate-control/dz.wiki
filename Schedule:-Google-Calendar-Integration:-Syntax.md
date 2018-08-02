# Calendar Integration

DZ reads the `title` (contains period description), `start`, `end`, `all day`, `recurrence` calendar fields and ignores the rest.

# General Syntax

Title field contains a period name followed by a colon, and several sections, separated by `,` or `;`:

* on/off
* voting
* setpoint
* dump priority

## On/Off

String literals `on` and `enabled` mean that the zone is ON during this period. This is the default behavior.

String literals `off` and `disabled` mean that the zone is OFF during this period. You have to explicitly specify this.

Setpoint value is ignored for a disabled zone, to make it easier to do one-off edits. However, it is still required.

## Voting

String literal `voting` means that if the zone is calling for heat or cool during this period, it will cause the HVAC unit to turn on. This is the default behavior.

String literal `non-voting` or `not voting` means that the HVAC unit will only turn on if any other *voting* zone calls for heat or cool.

## Setpoint

String literal `setpoint` or `temperature` followed by space, then a numerical value, and optional `C` or `F` unit modifier specifies the setpoint temperature.

There is no default for the setpoint.

Default temperature unit is `C` (degrees Celsius).
***
For more details, examine [net.sf.dz3.scheduler.gcal.StatuParser](https://github.com/home-climate-control/dz/blob/master/dz3-master/dz3-scheduler-gcal-v3/src/main/java/net/sf/dz3/scheduler/gcal/StatusParser.java).