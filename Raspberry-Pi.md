# Xep128 on Raspberry Pi

Xep128 is able to run on Raspberry Pi, though it's not a straightforward way to do so. Currently, no Makefile is created for cross-compiling, so you must compile Xep128 on the Raspberry Pi itself, which is quite slow. You must also compile SDL 2.0.4 as well. Other than these, Xep128 is able to run without any modification on the build process compared to the Linux way (hey, after all, Raspberry Pi also runs Linux ...). Of course the preparation work (Raspberry Pi, SDL related) is another story.

## Build Xep128 on Raspberry Pi

I used a good old model 1 B+. Personally I found SD card too slow and I also worried the intensive usage during my various test to "wear out" of the card. So I set up NFS mount from my PC and I used a chroot environment for my tests, but it doesn't matter too much.

Steps:

* Have an up-to-date system: `sudo apt-get update` then `sudo apt-get dist-upgrade`
* Update firmware: `sudo rpi-update`
* It's recommended to have a reboot at this point, as maybe new kernel or other important system component is upgraded.
* Raspberry specific packages: `sudo apt-get install libraspberrypi0 libraspberrypi-bin libraspberrypi-dev`
* Components you need for SDL: `sudo apt-get install build-essential libfreeimage-dev libopenal-dev libpango1.0-dev libsndfile-dev libudev-dev libasound2-dev libjpeg8-dev libtiff5-dev libwebp-dev automake`
* Download SDL source: `wget https://www.libsdl.org/release/SDL2-2.0.4.tar.gz`
* Unpack: `tar zxvf SDL2-2.0.4.tar.gz`
* Create a build directory, change there: `cd SDL2-2.0.4 && mkdir build && cd build`
* Configure SDL before compiling: `../configure --host=armv7l-raspberry-linux-gnueabihf --disable-pulseaudio --disable-esd --disable-video-mir --disable-video-wayland --disable-video-x11 --disable-video-opengl`
 * `--host=armv7l-raspberry-linux-gnueabihf` is for Raspberry Pi 2, **leave that out** on Raspberry 1
* Start the build process: `make`
* Install (the hopefully successfully) compiled stuff: `sudo make install`