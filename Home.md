# Victron VenusOs package for Elecrow 5" TFT display with capacitive touchscreen (RC050)

This package was developed for an older version of the display that has a mechanical backlight switch on the backside.
Display and touchscreen setup should also work with newer versions, but I have no information on how to switch the 
backlight with a GPIO pin.

The display backside looks like this:

![RC050-Backside](https://github.com/herrfrei/VeElecrowDisplay/assets/11308345/8a05348e-0be1-482b-bd32-edcbcab7a667)

The backlight switch is on the left (below the two Micro-USB sockets) and has the following pin assignment:

![Zeichnung2](https://github.com/herrfrei/VeElecrowDisplay/assets/11308345/56ba3fd5-bf48-4a53-9748-29877de94f24)

> [!warning]
> You can connect a GPIO pin directly to the backlight pin, but you must ensure that the switch is **never set to the ON** position. This would connect the 5 volts to the GPIO pin and **destroy** at least that pin!

The best way is to remove the switch with a soldering iron and connect two pin headers to the PCB pads (5V, backlight). Then you have the option to put a jumper on the headers to turn on the backlight all the time or use a jump wire between backlight and Raspberry GPIO pin.

