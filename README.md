# PIR motion alarm with LCD

An Arduino reads a passive infrared motion sensor, controls a buzzer and displays the motion state on a 16×2 LCD.

## Sketch and connections

| Component | Arduino pins |
| --- | --- |
| PIR output | D2 |
| Buzzer control | D3 |
| LCD RS, E | D7, D8 |
| LCD D4–D7 | D9–D12 |

Copy the [source](code) into an Arduino IDE sketch with `LiquidCrystal` installed. Replace nonbreaking spaces near the closing braces with ordinary spaces before compiling.

[View the screenshot](Screenshot%202025-02-23%20122815.png)
