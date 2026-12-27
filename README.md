# Arduino PIR motion alarm with LCD

A passive infrared sensor drives two outputs. The LCD shows the current motion state and the buzzer sounds when motion is detected.

[View the sketch](code) · [Open the project screenshot](Screenshot%202025-02-23%20122815.png)

![PIR motion alarm project screenshot](Screenshot%202025-02-23%20122815.png)

## Pin map

| Component | Arduino pins |
| --- | --- |
| PIR output | D2 |
| Buzzer control | D3 |
| LCD RS and E | D7 and D8 |
| LCD D4 through D7 | D9 through D12 |

## Try the sketch

Copy `code` into an Arduino IDE sketch with the `LiquidCrystal` library installed. Replace nonbreaking spaces near the final braces with ordinary spaces before compiling.

The sketch waits five seconds at startup and displays **Ready to Detect**. A LOW input shows **No Motion** for 500 ms. A HIGH input shows **Motion Detected!** and activates the buzzer for one second.

Because the sketch reads the input again after the delay, a sustained HIGH signal can produce repeated alerts.

---

[Explore my other projects](https://github.com/vaishnavikm12/vaishnavikm12#readme)
