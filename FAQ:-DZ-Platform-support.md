# Platforms DZ can run on

DZ as a whole can be run on any Linux.

* Development is currently being carried out on [Ubuntu 12.04.5 LTS](http://releases.ubuntu.com/12.04/);
* Current production box is [Raspberry Pi 2 Model B](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/) (more: [Raspberry Pi FAQ](https://github.com/home-climate-control/dz/wiki/FAQ:-DZ-on-Raspberry-Pi))
* Will probably build and work on any [Debian](http://www.debian.org/) derivative;
* Ran on [Fedora 13](https://fedoraproject.org/wiki/F13_one_page_release_notes) until July 2015;
* Builds on [Fedora 22 Server](https://getfedora.org/en/server/) with OpenJDK 8, runtime verification pending;
* Hardware and software compatibility tests are pending for [Sheeva Plug](http://en.wikipedia.org/wiki/SheevaPlug) ([Ubuntu 9.04](http://en.wikipedia.org/wiki/Ubuntu_9.04#Ubuntu_9.04_.28Jaunty_Jackalope.29)) and [Guru Plug](http://www.globalscaletechnologies.com/t-guruplugdetails.aspx) ([Debian](http://www.debian.org/)), but they're probably irrelevant by now.
* [Max OS X](http://en.wikipedia.org/wiki/Mac_OS_X) is also supported.

Even though DZ is written in Java, there are hardware specific subsystems:

  * 1-Wire: only serial adapter is supported at this time ([OWAPI was improved](http://diy-zoning.sourceforge.net/Development/owapi_changes.html) to run DZ, and it' been a while since changes were reconciled with [mainstream OWAPI](http://www.maxim-ic.com/products/ibutton/software/1wire/1wire_api.cfm));
  * [RxTx](http://users.frii.com/jarvi/rxtx/) on Windows was never checked in DZ context, may or may not work;
  * USB devices are probably not going to be supported or anything other than Linux (because of [javax.usb](http://javax-usb.org/) limitations).