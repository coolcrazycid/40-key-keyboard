# Compact 40 Key Keyboard

![alt text](images/14-pcb-inside-the-case.png)

## Why I Made It?

I made this keyboard for two key reasons. Firstly, I wanted to learn how to make a PCB as I want to get more into electronics. Secondly I wanted a keyboard with a compact form factor for purposes such as working in a café, going to school, or working around the house away from my desk. For this reason I made this keyboard.

## How does it Work?

My keyboard has 40 keys, and stays very compact. The keyboard is wired in a grid so we don't use use a pin for each key. There are keys num and sym allow the user to type numbers and symbols that dont have their own keys because of the compact form factor. These are accessed through seperate layers in the firmware. I also added a feature where pressing both shifts turns on Caps Word so its easier to type words in full caps.

## Specs

* 40 Keys, wired through 4 rows and 12 columns
* Rasberry Pi Pico Controller
* Soldered Switches
* 2 Layer PCB 231.6 x 79.2mm
* Plateless 3D-Printed case
* RMK Firmware with 4 layers

## Additional Screenshots
![alt text](images/02-schematic-with-pico.png)
![alt text](images/09-pcb-fully-routed.png)
![alt text](images/16-case-cut-in-half.png)

## Struggles and Lessons Learned
Through this process for me the biggest struggle was mounting the traces. I had trouble because the area around my rasberry pi got extremely tight and the traces were all difficult to fit. I learned that I should utilize both layers more effectively, space out my traces, and that I should have traced the rows and columns afterwards. 

## Parts
| Part | Quantity | Price (USD) | Shop |
|---|---|---|---|
| Custom PCB, 231.6 x 79.2 mm (pack of 5) | 1 | $12.90 | [JLCPCB](https://jlcpcb.com) |
| Greetech Brown tactile switches (5-pin) | 45 | $2.25 | [MechanicalKeyboards](https://mechanicalkeyboards.com/products/greetech-brown-50g-tactile) |
| Durock screw-in stabilizer | 1 | $2.75 | [MechanicalKeyboards](https://mechanicalkeyboards.com/products/durock-stabilizer-pcb-mount-screw-in-spacebar) |
| Stabilizer wire set (6.25u wire) | 1 | $2.00 | [MechanicalKeyboards](https://mechanicalkeyboards.com/products/mk-24k-gold-plated-mx-stabilizer-wire-set) |
| Raspberry Pi Pico (no headers) | 1 | $4.59 | [DigiKey](https://www.digikey.com/en/products/detail/raspberry-pi/SC0915/13624793) |
| 1N4148 diodes | 50 | $2.11 | [DigiKey](https://www.digikey.com/en/products/detail/onsemi/1N4148/458603) |
| Male pin header, 1x40 (snapped in half) | 1 | $1.23 | [DigiKey](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PRPC040SAAN-RC/2775214) |
| Keycap set | 1 | $19.69 | [Amazon](https://a.co/d/09FVhv7g) |
| M2 x 6 mm steel screws | 7 | $3.99 | [Amazon](https://a.co/d/06WWRoV0) |
| Shipping: JLCPCB | | $13.12 | |
| Shipping: MechanicalKeyboards | | $4.90 | |
| Shipping: DigiKey | | $4.99 | |
| **Total** | | **$74.52** | |
