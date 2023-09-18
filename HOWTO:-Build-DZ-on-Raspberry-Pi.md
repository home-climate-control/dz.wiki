## Before you start

This page describes the build process for the [deprecated version](https://github.com/home-climate-control/dz/tree/last-imperative-maintenance). It might be a good idea to [jump here](https://github.com/home-climate-control/dz/blob/reactive/docs/build/index.md).

## Prerequisites
* See hardware requirements at [FAQ: DZ on Raspberry Pi](https://github.com/home-climate-control/dz/wiki/FAQ:-DZ-on-Raspberry-Pi).
* 8GB SD card will be sufficient, though they're so cheap these days, you'd probably want to get a 16GB just for the peace of mind (update: 64GB seems to be the best bang for the buck as of 2019).
* [Raspbian](https://www.raspberrypi.org/downloads/). Will probably work on other distributions, but I haven't tested any.
* You will probably want to access this box over the network, so right after you boot the image, run `sudo raspi-config` and enable SSN access (from "Interfacing Options").

## Shell script to pull it all

This script will pull all components from their repositories and build them.

    #! /bin/sh
    # Out-of-the-box Raspbian doesn’t have necessary information to retrieve what’s needed
    sudo apt-get update && sudo apt-get -y upgrade

    # This will pull A LOT. Worry not, there’ll be enough space left on SD card afterwards.
    sudo apt -y install openjdk-8-jdk
    sudo apt -y install maven
    sudo apt -y install git

    mkdir -p dev
    cd dev

    # Feel free to run Maven with tests enabled, but this will take much more time, and
    # you may need to disable a couple of tests that usually fail on slow systems

    git clone https://github.com/climategadgets/jukebox
    (cd jukebox && mvn install -Dmaven.test.skip)

    git clone https://github.com/climategadgets/servomaster
    (cd servomaster && mvn install -Dmaven.test.skip)

    # Note that you can this skip this test to use the original xbee-api
    # (from https://github.com/andrewrapp/xbee-api). However, it's recommended
    # to use this version - it has some improvements that the original doesn't have.
    # Hopefully, at some point in the future they will merge back together.
    git clone https://github.com/home-climate-control/xbee-api
    (cd xbee-api/ && mvn install -Dmaven.test.skip)

    git clone https://github.com/home-climate-control/dz
    # If you're inclined to run this with tests, either install a browser that works
    # (Midori works for me, sometimes), or follow these instructions:
    # https://github.com/home-climate-control/dz/wiki/HOWTO:-Google-calendar-on-headless-system
    (cd dz/dz3-master && mvn install -Dmaven.test.skip)


Voila! DZ is installed into local Maven repository (`$HOME/.m2/repository`), along with all necessary dependencies.

This is how much space it takes (I'm using a 16G SD card):

    pi@pi2 ~/dev $ df -h
    Filesystem      Size  Used Avail Use% Mounted on
    rootfs           15G  2.9G   11G  21% /
    /dev/root        15G  2.9G   11G  21% /
    devtmpfs        460M     0  460M   0% /dev
    tmpfs            93M  276K   93M   1% /run
    tmpfs           5.0M     0  5.0M   0% /run/lock
    tmpfs           186M     0  186M   0% /run/shm
    /dev/mmcblk0p1   56M   19M   37M  34% /boot

Now that it's built, you can run it. Please proceed to [HOWTO: Run DZ on Raspberry Pi](https://github.com/home-climate-control/dz/wiki/HOWTO:-Run-DZ-on-Raspberry-Pi).

## Need help?

There's a lot of people that are already using DZ and will be willing to help at [Home Climate Control forum](https://groups.google.com/forum/#!forum/home-climate-control).