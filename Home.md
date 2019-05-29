# **PLDControl Software wiki**
PLDControl software is made for controlling pulsed laser deposition system. From program interface user can control optics stepmotor, two mass flow controllers and laser unit itself. PC is sending messages to Arduino microcontroller via serial port (default COM4) and to Ekspla NL301 laser via serial port COM1. 

Arduino is controlling MFC:s via two 12-bit Adafruit MCP4725 DAC-modules and stepmotor via L298D motor shield. Chamber outer surface temperature is measured by DS18B20+ digital thermometer, and measured gas flow values are read from MFC via Arduino analog inputs. Arduino code "_pld_control_arduino.ino_" is in PLDControl repository.

## **Main window:**
Main window consists controls, PLD vacuum system schematic and webcam image from the deposition chamber.
![](https://github.com/akperuht/pldcontrol/blob/master/Images/PLDControl%20MainForm%20view.png)
![](https://github.com/akperuht/pldcontrol/blob/master/Images/PLDControl%20MainForm%20view_on.png)

## **Logfile viewing window**
All serial communication messages and problems (apart from incoming measured data) is written to the logfile that can be viewed from Communication->Console
![](https://github.com/akperuht/pldcontrol/blob/master/Images/PLDControl%20ConsoleWindow%20view.png)