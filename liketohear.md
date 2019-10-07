# A framework for self-fitting of hearingaid-prototype in field research 
## Hardware list

The Hardware list is taken over from [A mobile hearing aid prototype based on openMHA] (https://github.com/m-r-s/hearingaid-prototype/wiki#hardware-list)
1. Roland CS-10EM Binaural Microphones/Earphones ~100€ (not produced anymore)
1. Semi-custom pre-amplifier design based on ELV circuit with 36dB amplification ~35€
1. Audioinjector.net (stereo) £17.50(w/o shipping) ~20€ 
1. Raspberry Pi 3 model B ~35€
1. SanDisk Ultra min. 8Gb microSDHC UHS-I card ~10€
1. Intenso Powerbank Q10000 ~15€
1. Bluetooth controller 8BitDo ZERO ~10€
1. Belt bag ~15€
1. USB stick 8GB ~5€
1. Total: approximately 250€ plus shipping

## Warning and disclaimer
First, a few words of warning:
Hearing aids are medical products! You use these instructions and the software at you own risk. The described device can produce very high sound levels. Exposure to high sound levels can permanently damage your hearing! You are responsible for the configuration of the device and the protection of your hearing.
Please read about the consequences of noise induced hearing loss before proceeding to the fun part: (https://www.nidcd.nih.gov/health/noise-induced-hearing-loss)

## Image download
SD-card image (version 2.0): https://cloudstorage.uni-oldenburg.de/s/eV4pKm9fU3W4Z2u/download?path=%2F&files=raspbian-openMHA-2.2.img.xz 
More infos and images: https://github.com/m-r-s/hearingaid-prototype/wiki/Image
Marc René Schädler signs the released images with GPG. The signatures can be found in the repository: https://github.com/m-r-s/hearingaid-prototype/tree/master/signatures

## Control app installation
Install the control app on your Raspberry Pi. 
1. Connect your Raspberry Pi to the internet. 
1. Clone the like liketohear-directory 
> git clone https://github.com/liketohear/liketohear
1. Navigate to the folder
> cd liketohear/resourcers
1. Execute start.sh
> ./start.sh


## Quick start
(see Detailed quick start for a more detailed description)
Connect the hardware according to the image
Turn fully to the right all knobs of the sound card
Download, extract, and copy the image to the SD card
Make sure that you don't wear the headphones!
Boot the hardware
Wait a minute (the first boot takes a bit longer)
The new default configuration (starting from version 0.3) will measure the feedback path with a loud noise on every boot (cf. Feedback)
Wait 30 seconds after the noise stopped
Try carefully if the loudspeakers of the headphones produce sound
Carefully plug-in the in-ear headphones
Take out the headphones immediately if you feel uncomfortable
Experience an altered perception of sound
Defaults
The default wifi-password is "openmha-wifi".
The default ssh user name is "pi" and the default password is "openmha".
The default openMHA configuration includes:
Multi-band dynamic compression
The default calibration assumes a pre-amplification of 36 dB. The sound card is by default limited to -25 dB full scale (FS) which is roughly 95 dB SPL. The simple default openMHA configuration loads a plugin for double buffering, calibration, dynamic compression, and sound file playback, where the default gain table (amplification scheme) is set to "no amplification".

## Set everything up from scratch
If you don't want to use the pre-configured SD-card image or if you want to know what has been done to create it, please read the Instructions.

## Configuration of the hearing aid
Welcome to the world of hearing aids!
We will have to solve (or should recognize) some very typical problems before you can really "use" the device. This includes the calibration of the microphones and loudspeakers, the processing latency, the limitations due to feedback, and finally the individualization, i.e., "fitting" to a specific hearing profile.

## Calibration
The goal of calibrating the setup is to achieve an agreement between physical values and internal values of sound pressure level (SPL). It is mainly required to correctly determine which sound levels can be heard by the prospective user, and which cannot.

###Latency
The signal processing after recording a signal and before playing it back takes some time, called latency. If the latency is too high it results in undesired perceptual artifacts.

## Feedback
Feedback is the portion of an emitted signal which is recorded by the microphones. It mainly depends on the acoustical paths from the loudspeaker to the microphone, i.e., on the physical connection between both. If feedback-times-amplification exceeds 100% for a certain frequency, the amplitude diverges which results in a loud and unpleasant tone. Hence, feedback limits the maximum amplification.

## Fitting
Hearing impairment is very individual. This requires fitting the provided amplification to the individual hearing profile. Excessive compression makes the distinction of soft and loud sounds difficult and also can affect speech intelligibility.