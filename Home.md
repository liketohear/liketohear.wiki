# A framework for self-fitting of hearingaid-prototype for field research 


<img src="https://user-images.githubusercontent.com/40722995/66923306-d4bc9e80-f028-11e9-8f9a-f6e8236fe91b.jpg" width=95%>

## Hardware list
The Hardware list is taken over from [A mobile hearing aid prototype based on openMHA](https://github.com/m-r-s/hearingaid-prototype/wiki#hardware-list) (plus USB-stick)
1. [Roland CS-10EM Binaural Microphones/Earphones](http://my.roland.com/products/cs-10em/) ~100€ (not produced anymore) 
1. [Semi-custom pre-amplifier design](https://github.com/m-r-s/hearingaid-prototype/wiki/Pre-amplifier) based on [ELV circuit](https://www.elv.de/smd-mikrofonvorverstaerker-komplettbausatz.html) with 36dB amplification ~35€
1. [Audioinjector.net](http://www.audioinjector.net/rpi-hat) (stereo) £17.50(w/o shipping) [~20€](http://shop.audioinjector.net/detail/sound_card/Stereo+Raspberry+pi+sound+card)
1. [Raspberry Pi 3 model B](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/) ~35€
1. [SanDisk Ultra 32Gb microSDHC UHS-I](https://www.sandisk.com/home/memory-cards/microsd-cards/ultra-microsd) card ~20€
1. [Intenso Powerbank Q10000](http://intenso.de/produkte_en.php?kategorie=32&&produkt=1481791802) ~15€
1. Belt bag ~15€
1. USB stick: SanDisk Cruzer Fit USB 8GB ~5€
1. Total: approximately 250€ plus shipping

<img src="https://user-images.githubusercontent.com/10296132/103158804-75c4ee80-47c2-11eb-974d-b154d96e24b3.jpg" width=80%>

## Warning and disclaimer
First, a few words of warning:
Hearing aids are medical products! You use these instructions and the software at you own risk. The described device can produce very high sound levels. Exposure to high sound levels can permanently damage your hearing! You are responsible for the configuration of the device and the protection of your hearing.
Please read about the consequences of noise induced hearing loss before proceeding to the fun part: (https://www.nidcd.nih.gov/health/noise-induced-hearing-loss)

## Image download and installation
The #liketohear installation needs to be done in two steps:
1. Download and install [SD-card image (version 2.0)](https://cloudstorage.uni-oldenburg.de/s/eV4pKm9fU3W4Z2u/download?path=%2F&files=raspbian-openMHA-2.0.img.xz). The image includes with the Linux-Distribution Raspbian 7 with the Stretch release and the [openMHA version 4.8.1.](https://github.com/HoerTech-gGmbH/openMHA/releases/tag/v4.8.1)
1. Boot SD-card, download and install [#liketohear web app control and logging extensions](https://github.com/liketohear/liketohear). 

## Installation SD-card image
Connect the hardware according to the image
* Turn fully to the right all knobs of the sound card
* Download, extract, and copy the image to the SD card ([This resource](https://www.raspberrypi.org/documentation/installation/installing-images/) explains how to install the downloaded SD-card-image on the SD-card.)
* Make sure that you don't wear the headphones!
* Boot the hardware
* Wait a minute (the first boot takes a bit longer)
* The new default configuration (starting from version 0.3) will measure the feedback path with a loud noise on every boot (cf. Feedback)
* Wait 30 seconds after the noise stopped
* Try carefully if the loudspeakers of the headphones produce sound
* Carefully plug-in the in-ear headphones
* Take out the headphones immediately if you feel uncomfortable
* Experience an altered perception of sound
* Defaults
  * The default wifi-password is "openmha-wifi".
  * The default ssh user name is "pi" and the default password is "openmha".
  * The default openMHA configuration includes:
  * Multi-band dynamic compression
    * The default calibration assumes a pre-amplification of 36 dB. The sound card is by default limited to -25 dB full scale (FS) which is roughly 95 dB SPL. The simple default openMHA configuration loads a plugin for double buffering, calibration, dynamic compression, and sound file playback, where the default gain table (amplification scheme) is set to "no amplification".

## Installation #liketohear extensions
Install the #liketohear extensions and control app on your Raspberry Pi:
1. Plug in your USB-stick (otherwise the app won't work)
1. Connect your Raspberry Pi to the internet. 
1. Clone the liketohear-directory from github into the first layer of your Raspberry file system:
> git clone https://github.com/liketohear/liketohear
4. Navigate to the folder
> cd liketohear/resources
5. Execute install.sh (please note: DON'T execute as root, means do NOT use "sudo")
> ./install.sh
6. Confirm restarting the Raspberry Pi

## Use the app-control
1. Connect your device (eg smartphone, tablet, laptop) to the WLAN of the Raspberry Pi. 

Default WLAN SSID "openMHA-wifi"

Default password "openmha-wifi"

2. Open your Browser and connect to the webapp by typing the URL into the address line:
> http://172.24.1.1:8888

3. Create your user-ID to log in
<img src="https://user-images.githubusercontent.com/10296132/67571066-51d7ca00-f733-11e9-839c-4f6a4b2a5a14.jpg" width="300">

4. Use the GUI control

<img src="https://user-images.githubusercontent.com/10296132/67571065-51d7ca00-f733-11e9-92dd-4f06c5e00a91.jpg" width="300">

Change position of the orange circle to alter the sound: 

louder:
> up 

emphasis on lower frequencies:
> left

emphasis on higher frequencies:
> right

Repeat measurement of the feedback path:
> "reset"-button

Stop amplification:
> "active"-button: off

## Change the installation
1. The installation is protected. This is done by an overlay. If you want to change anything at the installation you must first "unlock" this protection. When typing
> overlayctl status

You will get this output
> overlayctl enabled


To disable the overlay you need that command:
> sudo overlay disable


and reboot
> sudo reboot


Then the command 
> ovelayctl status


gives following output:
> overlay disabled 

