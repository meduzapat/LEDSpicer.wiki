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

Mame
Impulse
Actions
Blinker
Credits
Network
