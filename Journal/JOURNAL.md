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

![Sketches for the pcb design](https://cdn.hackclub.com/01a29b0b-cc17-7929-91b4-a57fc7239d30/paste-1797897569659.png)

**Total time spent: 3h**


# December 22th: <Making the design!>
<With starting to work on pcb, I needed to get a solid design that Im gonna make my tomagatchi based off. I wanted design something genuinely custom and unique, so i didnt want to have any basic shape. I decides using this upside down heart shape after so many different ideas.>>
![Sketches for the pcb design](https://cdn.hackclub.com/01a29b0b-cc17-7929-91b4-a57fc7239d30/paste-1797897569659.png)

<With the basic sketch done, I drew it out digitally and turned it into a dxf, and got my pattern on to the pcb with a rought layout of all the pieces. I still need to add the 3d Models for each one of these, but other than that, I also want to add some like custom art on to the piece but like just graphics>>
![3d Render of the pcb](https://cdn.hackclub.com/01a29bd0-485a-791b-bbf8-51ce3428601f/paste-1797910446876.png)

<Lastly for the day I made my silk screen art for this, and i think it came out pretty cool! and a little tracing but im gonna have to update is all>>
![3d view of silkscreen art](https://cdn.hackclub.com/01a29ca0-596d-7fe2-8ca5-d024e641f239/paste-1797924083424.png)


**Total time spent: 2h**

# December 22th: <Finishing the PCB!>
<fixed the footprints like the switches again, becuase i messed up the first time 
I fixed to footprints like the switches that I messed up with becasue. i accidentally lnked to wrong ones.
![switch footprint v2](https://cdn.hackclub.com/01a29ed2-3289-75a3-96b6-3429645cc4f5/paste-1797960904108.png)>>

<Then I worked on finishing up the routing, I tried to keep everything in the top layer, but with my wierd orrientation I had to use some routing in the back of the pcb. This took kind of long because I tried making the routing nice, but by the end i would have to reset because one of the routes required just became impossible, but here it is done!
![finished routing](https://cdn.hackclub.com/01a29eee-229f-7f81-90c1-4a9b2d8439df/paste-1797962734637.png)>>

<DRC Flagged a lot of errors, and one of them regarding the buzzer i swapped in had messed up with the eda import, so I had to fix the import for it, and then I added a gnd fill to both sides rather then just the back, because some of the connections for somereason were not connected to gnd. Other then that the rest were just silkart clipping warnings but I don't care if that parts gets clipped.
![DRC Start](https://cdn.hackclub.com/01a29eef-2396-7e78-bce5-bc761486027e/paste-1797962800744.png)


![DRC End](https://cdn.hackclub.com/01a29ef7-0382-76e5-ad58-301c06535fb4/paste-1797963316981.png)
>>
**Total time spent: 1.5h**


# December 22th+23: <Finishing the PCB! + Making BOM>
<Prepping The Pcb Submission with exporting gbr files, and actually writting up my readme. Most of it was easy, and just mostly taking screenshots and a little writting. I gotta clean up my file structure before submission though.
![image](https://cdn.hackclub.com/01a29f83-5b99-74a5-a1b9-e8dfe2cd630e/paste-1797972515062.png)>>
<Making the BOM was difficult, because I never imagined the pieces being so expensive, to ship. I had assumed that I would just order it from one place but between digikey and LCSC It seemed like both had their benefits and negative but balancing what pieces to get from each was confusing.>>

<Due Digikey not having the right screen, i decided to go with lcsc, but shipping was still to expensive imo. A problem i faced was that the 3.7v lipo battery was just not avaliable to purchase on either platforms so I'm buying it off amazon, btu now the cost of the items to expensive>>

<My Price is already super close to 40, so I dont think I'll be able to get a 3d Printed case, so I guess a lego case or plane pcb gonna have to work.>>

<SHIPPING + HANDLING MORE EXPENSIVE THEN THE PRODUCTS ![image](https://cdn.hackclub.com/01a2a477-c032-7bf3-b4a7-ce57403cce6a/paste-1798055640289.png)>>

**Total time spent: 2hr**

# December 23: <Designing the enclsoure>
<Starting to use onshape, I used it in the past, but when moving on to work on this project it was way differnet. THe base of the shape wasn't a outline that I could extract, but after multiple different techniques, had to make a custom spline object and use construction lines, to get the base model of the shell.
![image](https://cdn.hackclub.com/01a2a565-42a7-7599-a09f-b982897406f7/paste-1798071206021.png)>>
<Then I worked on the outer wall done, but the problem i faced was due to the way i drew the sketch, and not knowing that i had to disable the projection of the pcb, I was unable to select just the inner sketch to extreude for the base and the screen holes. I went against he proble of extruding the pcb shape and it extruded with the holes, so I had to find out a different method.
![image](https://cdn.hackclub.com/01a2a578-c49d-78c9-98ec-a59800f9ffa7/paste-1798072483908.png)>>
<After spending longer then i want to admit on trying to figure out how to get a good shape outline for the case, I finally got the bottom half done, with using the inset method, and disabling the ghost to get the selection, I was able to get some the top half and bototm half with the screw holes done ![ TopHalf Case](https://cdn.hackclub.com/01a2aa05-9333-7148-87ed-7461dbc2044b/paste-1798148820687.png)>>

<This is what the final case looked liek after making the holes and a better edge with proper allignment <![in assembly exported](https://cdn.hackclub.com/01a2aa07-c0da-74ae-afb1-ff2a4a54eaf7/paste-1798148963314.png)>>>>

**Total time spent: 3hr**

# December 25: <Making the firmware>
<Setting the arduino ide was really easy thanks to the guide and i got the board to show up asap!
![image](https://cdn.hackclub.com/01a2af4c-4c64-7b3e-b9bc-69f3376485a6/paste-1798237341589.png)>>
<I dont really know the langauge the code is written with so I just started off with following the guide one for one, then I start on what I want different from a normal one. My woragatchi is suppose to be like a reinforcment for when i work, so I made it so that every action is gonna require a certain amount of work time to do. Like eat is going to cost 30 min of work, while play is going to require 1 hour of work. The thing that i really want is a physical timer on the screen bec ause, when i work it helps me knowing how much longer i gotta work, so the screen would show how many minutes before the action is finished. I worked out the entire game flow and realized i needed 5 custom face sprites, and a symbol for each action. In total 7 custom sprites. HEre is my fav face
![face sleep](https://cdn.hackclub.com/01a2af5a-b567-7d07-95ab-70ad06668925/paste-1798238286714.png)>>
<I think the face art might be to high res its 64x64 but we'll find out when we actually build it so i mnot redoing all the art
![Over 300Lines of code of Art!!!!](https://cdn.hackclub.com/01a2af66-874c-7889-9e51-8e838f9a1fbd/paste-1798239060788.png)>>
<Since I didn't know how to code in this language, I heavily used ai in making the code. I attempted to read through all the code though and to the best of my ability add changes that I thought was viable, The entire code idea of the systesm were gerneated by me though, sorry if I wasnt suppose to use ai in the firmware part.>>


**Total time spent: 1.5hr**