**Q:** Will DZ run on Raspberry Pi Model A?  
**A:** Haven't tried, probably no.

**Q:** Will DZ run on Raspberry Pi Model B?  
**A:** Haven't tried, probably yes.

**Q:** Will DZ run on Raspberry Pi Model B+?  
**A:** Yes, it runs reliably. However, even though it runs just fine, it's painfully slow to tinker with - forget running anything over X Server forwarding, it'll take minutes to just refresh the screen once. For this reason, JMX control is out of question if JConsole is started on Pi itself, and remote invocation still needs to be figured out.

**Q:** Will DZ run on Raspberry Pi 2 Model B?  
**A:** Absolutely. It runs comfortably with full configuration, including RRD databases and JMX. Running the Swing Console over X Server forwarding is slow, though, so either run DZ on Pi's local X Server, or run it headless. Need to try running it on a local VNC server, this may produce better results.

**Q:** How do I build DZ on Raspberry Pi?  
**A:** Here is [HOWTO: Build DZ on Raspberry Pi](https://github.com/home-climate-control/dz/wiki/HOWTO%3A-Build-DZ-on-Raspberry-Pi).

**Q:** How do I run DZ on Raspberry Pi?  
**A:** Here is [HOWTO: Run DZ on Raspberry Pi](https://github.com/home-climate-control/dz/wiki/HOWTO:-Run-DZ-on-Raspberry-Pi).