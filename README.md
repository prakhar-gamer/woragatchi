# Woragatchi

## I wanna include the final build here instead
![Enclosure](https://cdn.hackclub.com/01a2b111-f02f-7528-9e0b-6caf27e840cd/paste-1798267071060.png)


## What Is This?
This is a tomagatchi, but rather then you taking the care of the pet by clicking the button, you take care of it by tracking how long you work. You start a 30min or 1 hour timer, and the rule is you pause it every time you stop working. Every time the timer finishes your little guy gets happy, or sad if you didn't do it for some time.

## Why did I make this?
I made this because I think having a bit more accountability and using this to track my genuine worktime, can help me improve myself, and just make the work a bit more enjoyable.

## What I learned?
Currently, I've mainly learned alot about reading spec sheets, resistors, and using software like kiCad, and OnShape better. I think when I physically build it then I would learn how to solder and build cool stuff physically and I think that would be really cool.

## How to Use it
To use the tomagatchi, when the screen is off any button wakes it up.
On Awake mode: The UP button feeds the glob (30 min), the middle button puts it back to sleep, and the bottom button is to play (60 min). During Timer Mode: up botton turns on/off display, middle button pause/resume timer, bottom button cancels the timer and goes back to the main screen.

## Specs

Microcontroler: XIAO ESP32 C3
Display: 0.96inch I2C OLED
Power: 3.7V 380mAh LiPo battery
Light: RGB LED
Input: 3 buttons
Buzzer: passive piezo Buzzer

## Features/How It Works
The Woragatchi is similar to a traditional tomagatchi but with the unique feature of having a timer based reward system. The timer is suppose to track how long you did something for, and every interval of time that the task requires, you get the reward for a woragatchi. It works through a tiny keychain device powered by a esp32C3, and uses 3 buttons to navigate the menues, with a screen that displays your woragatchi. Also eventually when I can physically use it the light could represent either battery health, or the health of the woragatchi. 

## 3D model
![Enclosure](https://cdn.hackclub.com/01a2b111-f02f-7528-9e0b-6caf27e840cd/paste-1798267071060.png)
![Pcb](https://cdn.hackclub.com/01a29f7a-d277-7f3b-90fe-a5116b7a5619/paste-1797971955427.png)

## PCB + Schem
![Schematic](https://cdn.hackclub.com/01a2b119-37c3-7e0f-8947-850d4cec005e/paste-1798267549414.png)
 ![PCb](https://cdn.hackclub.com/01a29f88-cb92-7beb-a888-2a1c8013b3fb/paste-1797972871801.png)

## BOM - w/o enclosure
| Product Name | Price | Link |
| --- | --- | --- |
| Seeed Studio XIAO ESP32-C3 | $6.62 | [LCSC](https://www.lcsc.com/product-detail/C18212168.html) |
| HS96L03W2C03 0.96" I2C OLED Display | $2.23 | [LCSC](https://www.lcsc.com/product-detail/C5248080.html) |
| HNR-1207PA6.5 Passive Piezo Buzzer | $0.46 | [LCSC](https://www.lcsc.com/product-detail/C22387765.html) |
| TSC016A04518A 4.5x4.5mm Tactile Switch | $0.55 | [LCSC](https://www.lcsc.com/product-detail/C2888493.html) |
| WS2812B-B/W SMD5050-4P RGB LED | $0.54 | [LCSC](https://www.lcsc.com/product-detail/C114586.html) |
| 330Ω 0805 Resistor | $0.41 | [LCSC](https://www.lcsc.com/product-detail/C101661.html) |
| 100nF 50V X7R 0805 Capacitor | $0.17 | [LCSC](https://www.lcsc.com/product-detail/C1711.html) |
| 1x2 2.54mm Right-Angle Pin Header | $0.76 | [LCSC](https://www.lcsc.com/product-detail/C42453951.html) |
| Custom PCB | $2.00 | [JLCPCB](https://jlcpcb.com/) |
| Qimoo 702030 3.7V 380mAh LiPo Battery | $6.99 | [Amazon](https://www.amazon.com/Qimoo-702030-3-7V-380mAh-Battery/dp/B0FT3HTSDX) |
| Shipping | $13.06 | Check Screenshots |
| Handling + Tax | $3.65 | Check Screenshots |
| **Total** | **$37.44** | |