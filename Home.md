# Welcome to the project LEDSpicer!
<p  markdown style="text-align: justify">
Do you have an arcade box or cabinet or any project with LEDs on it?<br>
Are you running Linux?<br>
You are maybe in the correct place.<br>

## What is LEDSpicer
LEDSpicer is a set of programs that will allow you to improve the usage and attractiveness of your arcade machine or similar project, it can handle several LED controller to create animations, interactions, effects and display profiles based on the user interaction<br>
It also have tools to control other devices like joystick restrictors.</p>

## The Problem
<p  markdown style="text-align: justify">On May 22 of 2018 I finished my DIY from scratch, full size arcade cabinet, that big box was my fourth arcade box ever made, this time I wanted it big, four players, 32" screen, with lights and everything on it.

![First Picture after finished](https://sourceforge.net/p/ledspicer/wiki/Home/attachment/fullsizePic001-small.png)

The hardware project began on March 2018 with a lot of work and passion, I always have been passionate about arcades.

To control the LEDs I got an Ultimarc Ultimate I/O board and latter a Ultimarc pacled64, all the hardware was in place and when I started working on setting up the software; I found that the number of options to control the LEDs panels on Linux are limited to only one.

##The solution
After checking my options, and with my developer background, I began writing this open source project around the first days of Jun 2018 , so now Linux users have one more option out there.<br>
I'm really bad at naming things, so I normally ask my wife for cool names for my projects, she came out with this name after a long explanation of what the program does, if you don't like the name, go speak with her... good luck....
</p>

## Supported controllers
* [Ultimarc Ultimate I/O](http://www.ultimarc.com/ipacuio.html) (96 LEDs).
* [Ultimarc PacLed64](http://www.ultimarc.com/pacled64.html) (64 LEDs).
* [Ultimarc NanoLed](http://www.ultimarc.com/nanoled.html) (60 LEDs (Experimental).
* [Ultimarc PAC Drive](http://www.ultimarc.com/pacdrive.html) (16 LEDs). 
* [GGG Led-Wiz](https://groovygamegear.com/webstore/index.php?main_page=product_info&products_id=239) (32 LEDs).
* [WolfWare Tech Howler](http://www.wolfwareeng.com) (96 LEDs) *discontinued link broken*.<br>
Check the [Devices](Devices) section for more info.

## Some features
* Very optimized, consumes almost no memory and CPU.
* Supports many different devices at the same time seamlessly, as a simple huge device, this simplifies the configuration process when the user wants to use several devices all together.
* RGB and single color elements can be used without complications..
* Elements can be grouped into the layout.
* Easily can be handled using a command line program to change the LEDs behavior using layouts, groups, or just elements..
* Multiple animations can be set to different groups.
* Layout, Groups or Elements can be changed based on triggers.
* Animations and Devices can be extended with plugins.
* Smooth transitions between layouts can be set.
* Integrated Hardware Test.
* Integrated Layout Test.
* Configuration dump for easy debug.
* The speed can be changed to increase or decrease the FPS when drawing on the layout.
* Add several different animation to the same Group to generate even more rich attraction modes.
* Extremely easy to create animations and layouts using XML.
* Several Color filters allow the combination of several animations in one, like masking, combine, etc.
* Multichannel sound output plugin with different modes can map to the sections of the layout.
* Pulse output plugin with multiple modes that allow the creation of several fading effects.
* Gradient output plugin with multiple modes to generate different gradient animation effects.
* Filler output plugin with multiple modes to generate nice filling effects.
* Random output plugin can generate nice and colorful effects.
* Serpentine output plugin, can generate different advancing effects.
* Runs on most Linux distribution and on Raspberry or PC hardware.
* Support for MAME output events, to turn elements or groups ON/OFF on the layout based on the games that support this, like credit buttons, player start, and other elements.
* Can load layouts based on game name, emulator, game controllers, defaults, etc.
* Rotate restrictors based on the MAME game.
* and much more...

## Sections
* [Installation instructions from source code.](Deployment)
* [Programs and basics.](Programs)
* [Glossary.](Glossary)
* [LEDSpicer daemon configuration file.](Configuration)
* [Colors file.](Colors)
* [Animation file.](Animations)
    * [Pulse.](Pulse)
    * [Gradient.](Gradient)
    * [Serpentine.](Serpentine)
    * [Random.](Random)
    * [Filler.](Filler)
    * [PulseAudio.](PulseAudio)
    * [FileReader](FileReader)
* [Profiles file.](Profiles)
* [Devices.](Devices)
* [Input Plugins.](Input Plugins)
    * [Mame.](Mame)
    * [Impuse.](Impulse)
    * [Actions.](Actions)
    * [Blinker.](Blinker)
    * [Network.](Network)
* [Emulation Station Integration.](Emulation Station Integration)
* [Attract Mode Integration](Attract Mode Integration)
* [Full Raspberry PI Setup](Raspberry PI Setup)
* [Full PC Setup](PC Setup)