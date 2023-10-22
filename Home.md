Compiling piHPSDR on Ubuntu 20.10 system wthout GPIO
John Melton edited this page on Mar 5, 2021 · [7 revisions](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO/_history)
 Pages 5
Find a page…
[Home](https://github.com/g0orx/pihpsdr/wiki)
[Compiling piHPSDR on an Apple Mac](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-an-Apple-Mac)
[Compiling piHPSDR on Raspberry Pi running Raspberry Pi OS](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Raspberry-Pi-running-Raspberry-Pi-OS)
[Compiling piHPSDR on Raspberry Pi running Ubuntu 20.10](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Raspberry-Pi-running-Ubuntu-20.10)
[Compiling piHPSDR on Ubuntu 20.10 system wthout GPIO](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO)
[Install System Requirements](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO#install-system-requirements)
[Install pihpsdr pre-requisites](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO#install-pihpsdr-pre-requisites)
[Fetch WDSP and piHPSDR source code from github](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO#fetch-wdsp-and-pihpsdr-source-code-from-github)
[Compile WDSP](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO#compile-wdsp)
[Edit the Makefile to comment out the GPIO option.](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO#edit-the-makefile-to-comment-out-the-gpio-option)
[Compile pihpsdr](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO#compile-pihpsdr)
[Install pihpsdr](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO#install-pihpsdr)
Clone this wiki locally
https://github.com/g0orx/pihpsdr.wiki.git
[Install System Requirements](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO#install-system-requirements)
sudo apt install -y build-essential git
[Install pihpsdr pre-requisites](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO#install-pihpsdr-pre-requisites)
sudo apt install -y libfftw3-dev libgtk-3-dev libpulse-dev libpulse-mainloop-glib0 libusb-1.0-0-dev
[Fetch WDSP and piHPSDR source code from github](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO#fetch-wdsp-and-pihpsdr-source-code-from-github)
I would recommend creating a directory '''github''' to download the source into:

mkdir github
cd github
Download the source:

git clone https://github.com/g0orx/wdsp.git
git clone https://github.com/g0orx/pihpsdr.git
[Compile WDSP](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO#compile-wdsp)
cd ~/github/wdsp
make clean
make -j4
sudo make install
Copy libwdsp.so to the pihpsdr install directory:

cp libwdsp.so ~/github/pihpsdr/release/pihpsdr
[Edit the Makefile to comment out the GPIO option.](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO#edit-the-makefile-to-comment-out-the-gpio-option)
cd ~/github/pihpsdr
Using your favourite text editor load Makefile.

Find the line with:

GPIO_INCLUDE=GPIO
Comment out the line:

#GPIO_INCLUDE=GPIO
Save the save.

[Compile pihpsdr](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO#compile-pihpsdr)
cd ~/github/pihpsdr
make clean
make -j4
make release
[Install pihpsdr](https://github.com/g0orx/pihpsdr/wiki/Compiling-piHPSDR-on-Ubuntu-20.10-system-wthout-GPIO#install-pihpsdr)
cd ~
tar xvf ~/github/pihpsdr/release/pihpsdr.tar
cd pihpsdr
sh ./install.sh
To enable the Desktop short cut, Right mouse click on the icon created on the Desktop and select Allow Launching.

Footer
© 2023 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
[Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
[Security](https://github.com/security)
[Status](https://www.githubstatus.com/)
[Docs](https://docs.github.com/)
[Contact GitHub](https://support.github.com/?tags=dotcom-footer)
