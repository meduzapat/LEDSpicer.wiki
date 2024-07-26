# LEDSpicer - Illuminate Your Arcade Experience

Welcome to the vibrant world of LEDSpicer – where creativity meets illumination in the realm of arcade cabinets and LED projects!

- 🕹️ Got an arcade box or cabinet with a hunger for LEDs?
- 🐧 Sworn allegiance to Linux in your tech endeavors?
- 🕹️ Seeking the perfect blend of animation and effects for your LED-laden joystick and button setup?
- 🕹️ Dreaming of joystick restrictors, the mechanical marvel that guides your joystick's path between 4 ways, 8 ways, 2 ways, and beyond?
- 🌐 Exploring arcade Linux distributions like Raspbian, RetroArch, and more for your gaming haven?

Look no further – LEDSpicer is your digital canvas for breathing life into LED controller boards, tailored for arcade cabinets and any project yearning for that luminous touch. Not only does LEDSpicer dazzle with LEDs and support joystick restrictors, but it seamlessly integrates with popular arcade Linux distributions, elevating your gaming experience to new heights.

## 🚀 The Joystick Odyssey:

May 22, 2018, witnessed the birth of my DIY masterpiece – a full-size arcade cabinet, my fourth endeavor into the realm of gaming nirvana. Four players, a massive 32" screen, and an array of illuminated joysticks and buttons; it was a behemoth of passion. The hardware odyssey kicked off in March 2018, fueled by dedication and an unyielding love for arcades.

### ⚙️ The Challenge:

![First Picture after finished](https://sourceforge.net/p/ledspicer/wiki/Home/attachment/fullsizePic001-small.png)

The challenge emerged when it was time to dance with the LEDs adorning my joystick and buttons. Armed with an Ultimarc Ultimate I/O board, the hardware was ready, but Linux, my trusted ally, presented a hurdle. The options for controlling these LED-embellished controls were as limited as tokens in an old arcade machine.

### 💡 The Solution:

In the spirit of open-source collaboration, Linux users now have a new ally in LED control, tailored not just for panels but also for the intricate dance of LEDs on joysticks and buttons. Embrace LEDSpicer as your versatile companion in the world of illuminated joystick creativity. With added support for joystick restrictors, precision meets illumination, creating a gaming experience like never before.

## 🕹️ The Arcade Linux Fusion:

Dig into the arcade Linux universe with LEDSpicer, seamlessly intertwining with distributions like Raspbian, RetroArch, and more. Elevate your gaming haven with the perfect marriage of LEDs, joystick precision, and the expansive world of arcade Linux distributions.

Now, why the name LEDSpicer, you ask? Well, I'm no wordsmith, so I enlisted the help of my brilliant wife. After an elaborate explanation of the program's essence, she conjured up the name. Don't fancy it? Take it up with her – best of luck!
Some people start calling it Splicer, for short !! 😃 

Embark on this luminous journey with LEDSpicer, where LEDs transcend mere illumination to become a vibrant expression of your joystick-driven creativity. Let the light show begin! 💫

## Supported LED Hardware:

- [**Ultimarc Ultimate I/O**](http://www.ultimarc.com/ipacuio.html) (96 LEDs).
- [**Ultimarc PacLed64**](http://www.ultimarc.com/pacled64.html) (64 LEDs).
- [**Ultimarc NanoLed**](http://www.ultimarc.com/nanoled.html) (60 LEDs - Experimental).
- [**Ultimarc PAC Drive**](http://www.ultimarc.com/pacdrive.html) (16 LEDs). 
- [**GroovyGameGear Led-Wiz 32**](https://groovygamegear.com/webstore/index.php?main_page=product_info&products_id=239) (32 LEDs).
- [**WolfWare Tech Howler**](http://www.wolfwareeng.com) (96 LEDs - Discontinued) *discontinued link broken*.<br>
Check the Devices section for more details and additional supported boards.

## Supported Restrictors and Rotators:

- [GroovyGameGear GP-Wiz40 RotoX](https://groovygamegear.com/webstore/index.php?main_page=product_info&products_id=235) (Rotator)
- [GroovyGameGear GP-Wiz49](https://groovygamegear.com/webstore/index.php?main_page=product_info&products_id=233) (Restrictor)
- [Ultimarc ServoStik](https://www.ultimarc.com/arcade-controls/joysticks/servostik/) (Restrictor)
- [TOS GRS Gate Restrictor](https://thunderstickstudio.com/products/tos-grs-4-to-8-way-restrictor-all-in-one-kit) (Restrictor)
- [Ultimarc UltraStik360](https://www.ultimarc.com/arcade-controls/joysticks/ultrastik-360-oval-top-clone/) (Restrictor)

## Features:

- **Optimized Performance:** Minimal memory and CPU usage for a seamless experience.
- **Multi-Device Support:** Handle various devices simultaneously as a unified entity, simplifying configuration.
- **RGB and Single Color Support:** Effortlessly use both RGB and single-color elements.
- **Group Elements:** Organize elements together to facilitate layout design and configuration.
- **Command Line Control:** Change LED behavior through layouts, groups, or elements with a simple command line program.
- **Multiple Animations:** Set multiple animations for different groups, enhancing visual appeal.
- **Trigger-based Changes:** Alter layouts, groups, or elements based on triggers.
- **Plugin Extension:** Expand animations and devices with ease using plugins.
- **Solenoid Handling:** Safely control solenoids by setting the duration of power delivery before cessation, ensuring proper operation and longevity.
- **Smooth Transitions:** Enjoy seamless transitions between layouts.
- **Hardware and Layout Testing:** Integrated tests for hardware and layout verification.
- **Configuration Dump:** Simplify debugging with a configuration dump.
- **Variable FPS Speed:** Adjust speed for dynamic FPS control during layout drawing.
- **Rich Attraction Modes:** Combine different animations in the same group for diverse attraction modes.
- **XML-based Animation and Layout Creation:** Easily create animations and layouts using XML.
- **Color Filters:** Use color filters for diverse animation combinations like masking and blending.
- **Multichannel Sound Output:** Map sound to different sections of the layout with multiple modes.
- **Pulse and ALSA Output Plugin:** Create various fading effects with different pulse modes.
- **Gradient Output Plugin:** Generate gradient animation effects with versatile modes.
- **Filler Output Plugin:** Craft impressive filling effects with multiple modes.
- **Random Output Plugin:** Infuse vibrant and colorful effects with randomness.
- **Serpentine Output Plugin:** Create distinct advancing effects with the serpentine plugin.
- **Platform Compatibility:** Runs on most Linux distributions, Raspberry Pi, or PC hardware; fully supported and tested on MiSTer.
- **MAME Output Events Support:** Seamlessly integrate with MAME events to control elements or groups based on game events.
- **Dynamic Layout Loading:** Load layouts based on game names, emulators, game controllers, defaults, and more.
- And much more to explore and enhance your LEDSpicer experience!

> **Demo Video:**
> 
> [![Demo Video](https://img.youtube.com/vi/DbuePBl1W0Y/0.jpg)](https://www.youtube.com/watch?v=DbuePBl1W0Y)
>
> Demo video with four pulse actors and one serpentine.

## Sections

- [Installation Instructions from Source Code](Installing-LEDSpicer)
- [Programs and Basics](Programs)
- [Glossary](Glossary)
- [LEDSpicer Daemon Configuration File](Configuration)
- [Colors File](Colors)
- [Animation File](Animations)
  - [Pulse](Pulse)
  - [Gradient](Gradient)
  - [Serpentine](Serpentine)
  - [Random](Random)
  - [Filler](Filler)
  - [PulseAudio](PulseAudio)
  - [FileReader](FileReader)
- [Profiles File](Profiles)
- [Devices](Devices)
- [Input Plugins](InputPlugins)
  - [Mame](Mame)
  - [Impulse](Impulse)
  - [Actions](Actions)
  - [Blinker](Blinker)
  - [Network](Network)
- [Emulation Station Integration](EmulationStationIntegration)
- [Attract Mode Integration](AttractModeIntegration)
- [Full Raspberry PI Setup](RaspberryPISetup)
- [Full PC Setup](PCSetup)
