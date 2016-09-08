**Q:** Will DZ run on Raspberry Pi Model A?  
**A:** Haven't tried, probably no.

**Q:** Will DZ run on Raspberry Pi Model B?  
**A:** Haven't tried, probably yes.

**Q:** Will DZ run on Raspberry Pi Model B+?  
**A:** Yes, it runs reliably. However, even though it runs just fine, it's painfully slow to tinker with - forget running anything over X Server forwarding, it'll take minutes to just refresh the screen once. For this reason, JMX control is out of question if JConsole is started on Pi itself, and remote invocation still needs to be figured out.

**Q:** Will DZ run on Raspberry Pi 2 Model B?  
**A:** Absolutely. It runs comfortably with full configuration, including RRD databases and JMX. The best way to run the Swing Console is to use a VNC server, X Server forwarding is much slower.

**Q:** How do I build DZ on Raspberry Pi?  
**A:** Here is [HOWTO: Build DZ on Raspberry Pi](https://github.com/home-climate-control/dz/wiki/HOWTO%3A-Build-DZ-on-Raspberry-Pi).

**Q:** How do I run DZ on Raspberry Pi?  
**A:** Here is [HOWTO: Run DZ on Raspberry Pi](https://github.com/home-climate-control/dz/wiki/HOWTO:-Run-DZ-on-Raspberry-Pi).

**Q:** What size SD card is enough?  
**A:** Fresh system and DZ build take [2.9GB](https://github.com/home-climate-control/dz/wiki/HOWTO%3A-Build-DZ-on-Raspberry-Pi). 4GB would probably be too small, 8GB would be enough ([pack-and-clear-logs](https://github.com/home-climate-control/dz/blob/master/dz3-shell/pack-and-clear-logs) script with default settings stabilizes disk consumption at about 5.4GB), and 16GB would be comfortable.

**Q:** What Java runtime needs to be used?  
**A:** Use Oracle Java 8 (it will get pulled in as a side effect of [building DZ on Raspberry Pi](https://github.com/home-climate-control/dz/wiki/HOWTO:-Build-DZ-on-Raspberry-Pi)). **Do NOT use OpenJDK**, it is known to segfault randomly, sometimes after many hours of uptime, and works about (I kid you not) ten times slower.

**Q:** How do I specify which Java runtime to use?  
**A**: One of ways that work is to add a `export JAVA_HOME=/usr/lib/jvm/jdk-8-oracle-arm-vfp-hflt/` line to `$HOME/.bashrc` (and then run `source $HOME/.bashrc` so it takes effect in the current session). Another way is to use [alternatives](http://www.unix.com/man-page/all/8/alternatives/) or [galternatives](http://www.unix.com/man-page/debian/1/galternatives/) - this is more permanent, but with system-wide effect.