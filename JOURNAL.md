---
title: "40 Key Keyboard"
github: "https://github.com/coolcrazycid/40-key-keyboard"
description: "A simple 40 key keyboard in a compact formfactor for daily usage and travel"
created_at: "2026-12-30"
---

# December 30th: Planning and Creating the PCB

Today I started the project and worked on it for around 3 hours. I originally started by planning out my keyboard. After looking online and seeing other designs, as well as my current keyboard. I realized I wanted an extremely compact keyboard. In compact keyboards there is something called layering where pressing multiple keys at a time can trigger another key such as the numbers. For this reason in my keyboard layout i have keys for "num" and "sym" in order to type numbers and symbols that would usually be inaccessible with my layout. After creating the keyboard I then created the schematic routing all my keys along with the matrix so we can later refer to each key by row and column. After that I created the pcb board which involved placing all the components and then drawing the traces. Drawing the traces was fairly difficult as I had to manage two different layers and make sure nothing overlapped in the same layers even with tight spacing. So in essence today I finished the layout, schematic, and pcb.

## Creating the Schematic
![alt text](images/01-rows-and-columns-wired.png)
![alt text](images/02-schematic-with-pico.png)

## Placing the Parts
![alt text](images/03-parts-dropped-on-board.png)
![alt text](images/04-keys-placed.png)

## Routing Traces
![alt text](images/09-pcb-fully-routed.png)

## Final PCB
![alt text](images/08-3d-view-pico-pins.png)


**Total time spent: 3h**

# December 30th: Creating the Case and Writing Firmware

In the later part of the day I created the case and wrote the firmware for the keyboard. When creating the case I decided to keep it simple and use an approach without a top plate. I also made sure that the usb port is easily accessible, and kept walls around my keyboard. I created simple pillars for my screw holes and will not use set screw inserts but rather just screw directly into it. I liked the idea of setting an assembly in context because when I had used onshape in the past I didn't do that and had to measure each part individually which took up a lot of time. After creating the case, I wrote all of the firmware. I decided to have an approach with 4 layers in order to get all of the functionaly for numbers, function keys, and symbols in a compact 40 key layout. I also added a few shortcuts and a Caps Word by pressing both of the shifts at once. 

![alt text](images/11-pcb-in-onshape.png)
![alt text](images/12-pico-under-the-board.png)
![alt text](images/13-finding-the-screw-holes.png)
![alt text](images/14-pcb-inside-the-case.png)
![alt text](images/15-case-with-screw-posts.png)
![alt text](images/16-case-cut-in-half.png)
![alt text](images/17-firmware-project-setup.png)

**Total time spent: 2h**