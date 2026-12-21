---
title: "woragatchi"
github: "https://github.com/prakhar-gamer/woragatchi"
description: "a little tomagachi that gets happy when u do ur work"
created_at: "2026-12-20"
---

# December 20th: <Starting Off!>

<I've seen tomagatchis so i wanna make one myself, too make my tomagatchi unique I think I'm gonna add like a light that it goes crazy when u click the button alot. So Far I've setup the repository, and downloaded kiCad. I struggled with setting up kicad with the proper footprints, but got my first schem symbol in! >>

[KiCad](https://github.com/prakhar-gamer/woragatchi)>

**Total time spent: 1h**

# December 21th: <Wiring up Schematics!>

<Finished Up power Schematic, going to setup easyeda to kicad, struggled with setting up EasyEDA2KiCad because somewhere in my zshrc file i had a open quote, and a path mismatch but i finally got the piece in it>>

<I decided to add a custom RGB led light that the tomagatchi can indicate its emotion with, I thought it would be pretty cool, so i decide to use this [one](https://www.lcsc.com/product-detail/RGB-LEDs-Built-in-IC_Worldsemi-WS2812B-B-W_C114586.html) and easyeda2kicad made it super easy to use too.>>
![Power Schem](https://cdn.hackclub.com/01a29994-33a2-7f09-9f02-bdcc1fc2aad5/paste-1797872955935.png)

<to add the RGB led, I needed to add a capicator and resistor to make sure the part wouldn't be damaged. Figuring out what capicator and resistor needed didn't take to long, but was kind of confusing.>>


<While I working linking the schematic to footprints, it turned out the buzzer was actually out of stock, and the oen on the guide wouldn't work because it was the wrong mm distance, so what I did was found a equivelent and replaced that. I ended up having to change a bit in the schematic>>

<Also while reviewing it the led wouldn't get power when it was disconnected so i switched its wire for 5v to 3v3. I ended up having to fix a bunch of footprints too, but it ended up done!>>

![Finished Schem](https://cdn.hackclub.com/01a29a77-d242-7649-97fc-6bcc581e8ef3/paste-1797887872292.png)


![KiCad w Screen](https://cdn.hackclub.com/01a299b0-d175-7d54-b80a-74931d4a7e80/paste-1797874831340.png)

**Total time spent: 3h**
