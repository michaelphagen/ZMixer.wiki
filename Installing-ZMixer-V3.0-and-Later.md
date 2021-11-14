## Install ZMixer

## Video Instructions
[![Link to Video instructions](https://img.youtube.com/vi/bwLDrwTL1v0/0.jpg)](https://www.youtube.com/watch?v=bwLDrwTL1v0)

Open the following link - https://github.com/michaelphagen/ZMixer/releases/latest
This will direct you to the latest version of ZMixer, which at the time of writing is 3.0, but may be a later version depending on when you are reading this.

On the page that opens up, click the .zip file under assets download it


Expand the .zip file and then drag the application into your applications folder



While holding the control key, click on the ZMixer application, then select Open. A security warning will appear. Select Open



The first time you open Zoom Mixer a few more permissions popups may appear. 
Click OK on “Zoom Mixer would like to access the microphone”. This is required for the software to work
You may also be asked if you want Zoom Mixer to access your key commands/keyboard shortcuts. You can say yes to this if you would like to program a key command to mute your microphone, but it is not necessary.
If you do not have SoundFlower installed on your system, you will be asked to install it or have ZMixer install it for you. You may click “Go to the download” and follow the instructions written by Matt Ingalls (the developer of SoundFlower) or click “Install it for me” to have ZMixer download if for you.

If you click “Install it for me”, you will be asked for your computer password so that SoundFlower can be installed.

On Most systems, you will then be asked to approve the kernel extension for SoundFlower

To do this, navigate to System Preferences > Security & Privacy > General, unlock the lock to make changes, and select “Allow”

Finally, click OK in the ZMixer dialog, and wait ~5 minutes for SoundFlower to install. You will be asked for your password again.

When the installation has finished, restart your computer.



The first time you use ZMixer, you’ll need to set your Microphone and monitoring devices. To do this, first click “Open Audio Settings”, 

and then in the following menu select your microphone device (this may be a headset, audio interface, or some other device that you use as your microphone) and you monitoring device (which should be the device you normally use to listen to audio from your computer). In my case, I’ve selected “Built-in Microphone” as my Microphone device and “HDMI (1)” as my monitoring device


Be sure to select the channels on your Microphone device that you are using. If you are using a headset, webcam microphone, or similar device, simply set both L and R to 1. Otherwise set the values to the inputs on your microphone device that you are using.




You can test that your microphone is working correctly by speaking into it and observing the Gated Microphone Input meters.

 
 
Routing Computer Sound from Other Applications
ZMixer will automatically set your system output to the output device as Mixer & Monitoring, but it is good to double check that this has been done successfully by going to System Preferences > Sound.

If you are using a DAW, non-linear video editor, or any other program that allows you to select an audio output device, you will need to set that device to Mixer & Monitoring. The following image is an example from Logic Pro X
.
To test that your computer sound is routed correctly, play any video or audio file and observe whether your computer sound meters are blinking. You should also be able to hear the audio