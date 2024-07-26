# Input Plugins

Input plugins are small programs designed to read various kinds of input data.
Using a configuration map, these plugins interact with elements and groups on the layout.
Each profile can have an inputs section containing multiple input files.
The input plugins are generally loaded from the directory: `/usr/shared/ledspicer/inputs`.

## Inputs section

The inputs section inside any profile file will looks like this:
```xml
<inputs>
    <input name="Plugin file 1"/>
    <input name="Plugin file 2"/>
    <input name="Plugin file 3"/>
</inputs>
```

## Input Files

And inside "Plugin file 1.xml" you can set your input plugins like this:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<LEDSpicer
    version="1.0"
    type="Input"
    name="Plugin Name"
    listenEvents="comma_separated, list_of_devices"
>
    <map
        type="Group"
        target="player 1"
        trigger="2"
        color="Red"
        filter="Normal"
    />
    <map
        type="Element"
        target="P1_BUTTON1"
        trigger="4"
        color="Green"
        filter="Normal"
    />
</LEDSpicer>
```

## Available Plugins

This input plugins are currently available:
* [Mame](#mame)
* [Impulse](#impulse)
* [Actions](#actions)
* [Blinker](#blinker)
* [Network](#network)

### Mame

This input plugin listens for output from MAME on port 8000. By mapping elements and groups to specific MAME output events, you can control LEDs, knockers, lamps, solenoids, relays, switches, and more.
Games like Galaga, Dig Dug, OutRun, Terminator 2, and many others, utilize MAME's output system.

### Setup
**Step 1.**
To activate this feature, edit the mame.ini file in any MAME version after 0.107u4 and set the output to network.

_Raspberry Pi Note: This feature does not currently work with any RetroArch-installed version of MAME. You will need to compile your own vanilla version of MAME on a Raspberry Pi to use this feature or use a core that provide output._
_The first version of MAME to install cleanly on a Raspberry Pi is version 0.169._

```sh
output network
```
Or pass `-output network` on the command line.

To find events being reported by Mame on port 8000, use the following command:
```sh
nc -v localhost 8000
```
Once you have a list of events being used for a specific game, you can add them to an inputs profile. Common events reported by Mame may look like
```sh
led0=1
led0=0
led1=1
led1=0
```
**Step 2.**
Create an input file and save it in the /usr/shared/ledspicer/profile/inputs folder (ex. `/usr/shared/ledspicer/inputs/digdug.xml`).
See Parameters and Examples below for details.

**Step 3.**
Add an input event to one of your profiles. (ex. `/usr/shared/ledspicer/profiles/profile_arcade.xml`, or `/usr/shared/ledspicer/profiles/arcade/digdug.xml`).

Add the name of your input XML file to the profile:
```xml
<inputs>
    <input name="digdug"/>
</inputs>
```
#### Parameters
There are 3 required parameters, the parameters must have the following values:
* version="1.0"
* type="Input"
* name="Mame"

#### Example
```xml
<?xml version="1.0" encoding="UTF-8"?>
<LEDSpicer
    version="1.0"
    type="Input"
    name="Mame"
>
        <!-- Example with element -->
        <map
            type="Element"       <!-- <<< Set it to Element  -->
            target="P1_BUTTON1"  <!-- <<< The element to change -->
            trigger="led0"       <!-- <<< The mame event -->
            color="White"        <!-- <<< The color to change -->
            filter="Normal"      <!-- <<< Filter to use -->
        />
        <!-- Example with group -->
        <map
            type="Group"         <!--  <<< Set it to Group. -->
            target="Group name"  <!--  <<< The group name. -->
            trigger="led1"       <!-- <<< The mame event. -->
            color="White"        <!-- <<< The color for the group. -->
            filter="Normal"      <!-- <<< The filter for the color. -->
        />
</LEDSpicer>
```
***
### Impulse

This input plugin lights an element or group when an input is triggered.
You can illuminate any element or group you wish and assign multiple triggers to the same element, such as a joystick with four directions.
Additionally, you can use different colors for each direction if desired.

#### Setup
You will need to use `inputseeker` program in the terminal, to find the listenEvents and the triggers.

#### Parameters
* name that will be Impulse

#### Example
<?xml version="1.0" encoding="UTF-8"?>
<LEDSpicer
	version="1.0"
	type="Input"
	name="Impulse"
>
	<listenEvents>
		<listenEvent name="usb-HID_0838:8918_E462B02353194D32-event-joystick" />
		<listenEvent name="usb-HID_0838:8918_E462B02353194D32-if01-event-joystick" />
	</listenEvents>
	<maps source="usb-HID_0838:8918_E462B02353194D32-event-joystick">
		<map
			type="Element"     <<< Set it to Element
			target="P1_MOUSE1" <<< Element to light when the event is triggered.
			trigger="272"      <<< The input code, use input seeker to find the correct value.
			color="White"      <<< The color to use.
			filter="Combine"   <<< Filter to use.
		/>
		<map
			type="Element"
			target="P1_BUTTON2"
			trigger="306"
			color="Blue"
			filter="Combine"
		/>
	</maps>
	<maps source="usb-HID_0838:8918_E462B02353194D32-if01-event-joystick">
		<map
			type="Element"
			target="P2_BUTTON1"
			trigger="305"
			color="Blue"
			filter="Combine"
		/>
		<map
			type="Element"
			target="P2_BUTTON2"
			trigger="306"
			color="Blue"
			filter="Combine"
		/>
		<map
			type="Element"
			target="P2_BUTTON3"
			trigger="311"
			color="Blue"
			filter="Combine"
		/>
	</maps>
</LEDSpicer>

### Actions
### Blinker
### Credits
### Network
