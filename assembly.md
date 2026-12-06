## Assembly instructions

Here live the assembly instructions for the Core Rope Memory Christmas Sweater.
The instructions assume someone relatively new to soldering (and PCBs), more advanced tinkerers: skip as you please.

Imho it's doable for total beginners, you'll need some patience then tho.

If you already have a board, here's the [assembly and operating manual](ugly_sweater_manual.pdf).
This leaflet provides some teeny tiny historical contezxt as well and its looks are inspired by 60s/70s electronics manuals and magazines (I'm trapped in a Canva subscription for my DnD campaign so I'm making good use of that subscription...).

Assembly duration: including winding the toroids (donuts), soldering and weaving, an afternoon.

## Parts

For the full eight bits (see [BOM.csv](BOM.csv) for the PCB footprints and reference designators):

### Electrical Components

- 3x 100nF capacitor, ceramic
- 8x 1nF capacitor, ceramic
- 1x 1uF capacitor, electrolytic
- 1x 10uF capacitor, electrolytic
- 9x BAT85 Schottky diode, eg https://www.mouser.de/en/ProductDetail/78-BAT85S
- 8x 5mm LED, colour of your choice
- 2x LM339N quad comparator, eg https://www.mouser.de/en/ProductDetail/595-LM339N
- 1x SN74HC14N Schmitt-trigger inverter, eg https://www.mouser.de/en/ProductDetail/595-SN74HC14N
- male pin headers, 2.54mm, I used them for the pickup winding ends and the programming wire ends, so 18 individual pins in total (just get a bag...)
- female pin headers, 2.54mm, for the other side of the pickup windings and programming wire: 4x 1x4 and 2x 1x1 (again, bag)
- optional: 1x 1x2 male pin header and matching female connector for the battery holder, if you prefer not to solder its wires directly to the PCB
- 1x 2N7000 N-channel MOSFET, eg https://www.mouser.de/en/ProductDetail/512-2N7000D74Z
- 9x 1MOhm resistor
- 8x 2kOhm resistor
- 1x 2.2 kOhm resistor
- 1x 100kOhm resistor
- 1x 10kOhm resistor
- 1x 150Ohm resistor
- 1x 220Ohm resistor
- 1x right-angle SPDT slide switch, https://www.mouser.de/en/ProductDetail/611-OS102011MA1QN1

### Other components and materials

- the PCB (see step 0)
- 8x ferrite donuts, TDK B64290L44X830, https://www.mouser.de/en/ProductDetail/871-B64290L44X830
- a spool of enamelled copper wire, 0.32mm (28 AWG) is a comfy diameter
- programming wire: some sort of insulated single-core wire ideally, thin enough to fit through the donuts
- weaving yarn, not too thick, in a colour of your choice
- cotton warp yarn for setting up the loom
- a 3xAA battery holder (a standard one will do, I like the ones with a cover)
- 3xAA batteries
- optional: 3x DIP-14 IC sockets (one for each IC)
- optional: heat-shrink tubing

### Tools and supplies

- soldering iron (desoldering pump optional)
- tweezers, pliers, cutters, scissors
- optional: wire stripper, but a knife will do
- solder
- optional but useful: flux and alcohol wipes to get rid of the residues later, Kapton tape
- a small stick shuttle for weaving, but your hands or a toothpick will do as well (it's really not a large patch)
- sandpaper (or again, a knife) to remove the enamel from the enamelled wire
- sewing needles and generic sewing thread

## Step 0: Getting the PCB

### Fabrication

To order a PCB from a manufacturer, all you need is the so-called Gerber files in a .zip.
For this project you find said zip in [fabrication/ugly_sweater_gerbers.zip](fabrication/ugly_sweater_gerbers.zip).

Common fabs (the places where you have your PCB manufactured) are for example [PCBWay](https://www.pcbway.com/orderonline.aspx), [JLCPCB](https://jlcpcb.com/), [Seeed Fusion](https://www.seeedstudio.com/fusion_pcb.html), [Elecrow](https://www.elecrow.com/pcb-manufacturing.html), [AISLER](https://aisler.net/en-US), [Eurocircuits](https://www.eurocircuits.com/) and [OSH Park](https://oshpark.com/). Not all of them offer the same colours and finishes (but purple sweaters are cute, too).

Upload the zip file on the manufacturer's website, where it says upload zip.

Check in the preview (if available) that the board looks like a sweater and has an open area in its body.

With most fabs you should be able to leave most of the default settings as is.

The important settings you should choose somewhere (if they're not automatically detected):

- 2-layer PCB
- board thickness: 1.6mm is a reasonable standard option
- solder mask colour: this will be the main colour of your sweater, various fabs offer various solder mask colours, just pick your favourite (and keep the price in mind ;), green is usually standard and therefore cheapest)
- silkscreen colour: the colour of the patterns and text on your sweater, usually white or black, choose something you can read (i.e. not white on white, but I don't think fabs do this anyways)!
- finish: HASL (or lead-free HASL) is usually the default and will look silvery, ENIG has a thin layer of gold (as in actual gold) and will therefore be golden and more expensive. For this kit I'd go for a lead-free finish.
- sometimes manufacturers place a number or their logo on the board, you probably want to untick that option

When placing your order, keep your location's customs in mind.

## Step 1: Prepare the donuts

In this step you'll wind the enamelled wires around the ferrite donuts and then attach male headers to them (the last step is optional but makes the setup a lot more convenient and less error prone).

For the full byte we need eight ferrites (four for the nibble) and we go for 30 turns around each.

1. Cut the enamelled wire into a length of approximately 80cm for the first donut (check how much you actually need before cutting the rest). Insert one end into a donut so that approximately 10cm stand out (this length will determine how much loose wire there is on the final sweater, if you're good with wires and fine motor skills, you can make it shorter, check on the sweater). Then tightly wind the wire around the donut 30 times. One turn means the tip of the wire goes through the hole. Leave enough wire at the other end to reach the headers, too. For both your sanity and aesthetics try to space the turns evenly and tightly and wind in the same direction throughout each donut (the direction does not really matter tho, it will work with varying directions as well!).

    Repeat for all four or eight donuts.

2. From each wire end, scratch or sand off about half a centimetre of the enamel. Tin the exposed copper with solder and solder the short side of a male header pin to each end. It helps for strain relief to use a small piece of heat-shrink tubing on that joint (you may want to slide this onto the wire before you solder).

3. For the programming wire, cut a piece long enough to go through all your donuts and reach J2 and J3. Strip the insulation from both ends and solder a male header pin to each end, just like before.

## Step 2: Solder the electronics

<p align="center">
  <img src="assets/sweater_byte_back.jpg" width="65%" alt="Populated component side">
  <br>
  <em>Component side of the full byte.</em>
</p>

You can either assemble a byte (full eight bits) or just a nibble (4 bits), the sweater is designed in a way that 4 LEDs alone will work and look good. I'd recommend you start with 4 bits, test and then, if you want the full byte, continue with the other 4 bits instead of soldering all in one go (theoretically you could solder just one bit, but we don't want to exaggerate).

The following solder order is my recommendation, not something that must happen in that order.

If you want to solder the pickup windings and programming wire directly to the board instead of using pin headers, skip soldering J2, J3 and J6–J9 and save the tests for after Step 3. Do connect the battery holder to J1 as described under Test your nibble, but leave the batteries out until you have finished soldering.

Begin with the parts on the back, meaning the side with the quotes. The little labels on the PCB (R1, C1, IC1 and so on) tell you where each part goes. Keep the batteries disconnected while soldering. Insert the parts from the indicated side and solder their legs from the opposite side.

### First nibble

1. Start with the large flat parts, the ICs. Solder IC2 (SN74HC14N) and IC3 (LM339N), or solder the sockets and insert the ICs if you opted for sockets. Align the little notch on the IC with the notch on the symbol on the board.

2. Solder the resistors next, orientation doesn't matter. The colours below are for four-band / five-band resistors, without the final tolerance band (which can vary):

    - R1, R2, R3, R4, R22: 1MOhm (brown, black, green / brown, black, black, yellow)
    - R9, R10, R11, R12: 2kOhm (red, black, red / red, black, black, brown)
    - R17: 2.2kOhm (red, red, red / red, red, black, brown)
    - R18: 100kOhm (brown, black, yellow / brown, black, black, orange)
    - R19: 10kOhm (brown, black, orange / brown, black, black, red)
    - R20: 150Ohm (brown, green, brown / brown, green, black, black)
    - R21: 220Ohm (red, red, brown / red, red, black, black)

    Clip off the legs with cutters.

3. Solder the Schottky diodes D1, D2, D3, D4, D5: polarity matters here! Align the little black stripe on the diode with the stripe on the symbol on the PCB and the K (for cathode).

    Clip off the legs

4. Solder the ceramic capacitors, if necessary keep them in place with Kapton tape. For the ceramics, direction does not matter.

    - C1, C3: 100nF (104)
    - C4, C5, C6, C7: 1nF (102)

    Don't forget to clip off the legs

5. Solder the slide switch SW1, keep it in place with Kapton tape if necessary (I don't think I need to say this but the slide toggle points outwards to the edge of the PCB)

6. Solder the MOSFET Q1 (2N7000), align the curve and the flat side with the curve and the flat side of the symbol on the PCB

7. Solder the electrolytic capacitors. Polarity matters here! Align the stripe with - on the capacitor with the white half of the symbol on the PCB (the longer, positive leg goes into the hole marked +).

    - C12: 1uF
    - C13: 10uF

    You remembered to clip off the legs, right?

    Flip the board and do the LEDs on the front now.

8. Solder the first four LEDs, D10, D11, D12, D13. Polarity matters here! Align the flat side of your LEDs and the shorter leg with the flat side of the symbol on the PCB. Use Kapton tape to keep the LEDs in place and aligned if necessary.

    And yes, the legs.

9. Solder the female headers J6 and J8 (1x4), J2 and J3 (1x1) on the front, hold in place with Kapton tape if necessary.

### Test your nibble

<p align="center">
  <img src="assets/sweater_bare_nibble.jpg" width="60%" alt="Four cores connected without woven fabric">
  <br>
  <em>Testing the nibble before weaving.</em>
</p>

You can now test your 4 bits of sweater! However, to do so you need a power supply. With the batteries out of the holder, solder the battery holder wires to J1 on the back (red wire to +, black to -). If you opted for a detachable connection, fit the header and matching connector instead.

Connect one end of each of your four donuts to J6 and the other to J8, one donut per signal pin. All four pins of J8 are ground. J6 pins 4, 3, 2 and 1 correspond to D10, D11, D12 and D13 respectively (the square pad is pin 1).

Thread your programming wire through all four of your donuts for a first test and connect one end of it to J2, the other to J3.

Check for stray solder bridges, insert the three AA batteries and power on the board. All your LEDs should glow now. Congratulations on your nibble!

Feel free to play around with it, you can rearrange the programming wire with the board powered on. Ideally you test each bit and whether they glow independently: route the wire through just one donut at a time and check that only its LED lights up, then bypass all four and check that none glow.

When you're happy, you can skip to Step 3 if you only want a nibble. Otherwise switch the board off, remove the batteries and disconnect the holder if you used a detachable connection. You can leave the soldered-on holder in place if it doesn't get in your way.

### The remaining four bits

Flip back to the component side and solder the rest of the board in the same way as before:

10. Solder the remaining IC1 (LM339N) or its socket. Align the little notch with the notch on the symbol on the board. If you used a socket, don't forget to insert the IC.

11. Solder the remaining resistors, orientation doesn't matter:

    - R5, R6, R7, R8: 1MOhm (brown, black, green / brown, black, black, yellow)
    - R13, R14, R15, R16: 2kOhm (red, black, red / red, black, black, brown)

12. Solder the remaining Schottky diodes D6, D7, D8, D9. Align the little black stripe on the diodes with the little black stripe and the K on the PCB.

13. Solder the remaining ceramic capacitors, orientation doesn't matter.

    - C2: 100nF (104)
    - C8, C9, C10, C11: 1nF (102)

    Remember to cut off the legs in between.

    Flip the board to solder the last four LEDs.

14. Solder LEDs D14, D15, D16, D17. Align the flat side of the LED and the shorter leg with the flat side of the symbol on the PCB.

15. Solder the remaining female headers J7 and J9 (1x4) on the front.

### Test your byte

<p align="center">
  <img src="assets/sweater_byte_process.jpg" width="50%" alt="Testing the full byte">
  <br>
  <em>Testing the full byte.</em>
</p>

You're now ready to test the full byte! Reconnect the battery holder if you removed it (with the batteries out if you need to solder it).

Connect your remaining four donuts to J7 and J9 as you did before (J7 pins 4, 3, 2 and 1 correspond to D14, D15, D16 and D17, all pins of J9 are ground). Then thread the programming wire through all eight donuts. Connect it to J2 and J3 again. Check for stray solder bridges and insert the batteries.

When you power the board all LEDs should glow. Congratulations on your byte of Core Rope Memory!

Check that each LED lights independently and that none glow when the programming wire bypasses all the donuts. Play around with it, test all 256 possible states if you want to ;)

If at any point this looks absolutely chaotic and like enamelled wire spaghetti: fear not, it can still work perfectly fine and you can fix the aesthetics later (most likely, if you didn't tie knots ;))

Note: the pin headers are optional and for re-programming comfort. If you're happy with a certain configuration, you could also skip them and turn your memory into permanent, proper read-only memory by soldering the programming wire and pickup wires directly to the board. In that case do the weaving in Step 3 before making the final connections.

## Step 3: Weaving

Switch off the board, remove the batteries and unplug the donuts and programming wire before weaving (if you used the headers).

If you used flux for soldering, make sure to thoroughly remove any residues before this step or your sweater will look and feel as greasy as mine.

<p align="center">
  <img src="assets/sweater_weaving_process.jpg" width="60%" alt="Warp threads and weaving in progress">
  <br>
  <em>Setting up the loom and weaving the patch.</em>
</p>

1. Prepare the mini-loom:
    Your board has little notches on the sides. Wind the cotton warp yarn from side to side across the opening, using the notches to hold it in place, and tie it together on the back (see pics). You want this nice and taut, without bending the board (tho I have to admit, I'd be kinda impressed if you manage to bend the board).

2. Weave your weaving yarn through the warp threads:
    Alternatingly move the thread over and under the warp threads, then change direction and repeat until done. On each new row go under the threads you went over on the previous row and vice versa. Tie off the loose ends on the back.

3. Finally arrange your donuts on your woven patch and fixate them with normal sewing thread in a way that you can still move your programming wire through them freely. I'm sure you can do this more orderly than I did ;)

4. Plug the pickup windings and programming wire back in as before and route the programming wire to your liking (or solder the wires directly if you skipped the headers, ideally don't burn your woven patch). Secure the battery holder somewhere it won't pull on the wires. Insert the batteries and switch on the sweater again.


<p align="center">
  <img src="assets/sweater_weaving_done.jpg" width="55%" alt="Woven patch before attaching cores">
  <br>
  <em>The woven patch before attaching the donuts.</em>
</p>

<p align="center">
  <img src="assets/sweater_nibble_done1.jpg" width="55%" alt="Completed four-bit sweater">
  <br>
  <em>The finished nibble.</em>
</p>

<p align="center">
  <img src="assets/sweater_byte_done1.jpg" width="55%" alt="Completed eight-bit sweater">
  <br>
  <em>The finished byte.</em>
</p>

And that's it.
You've successfully woven a piece of memory! I hope not only literally but also figuratively (in your brain, ha), and I hope you enjoyed this little time travel into computing history!


## Common causes if your LEDs don't light up

1. Check the programming wire and pickup wire connections: while the wires themselves may look like spaghetti and will even work if you bend them into a ball, their contacts must be good for this to work.
2. Check battery contacts and voltage.
3. Check the orientation of the parts where it mattered.
4. With the board switched off, check that the enamel is really removed from the ends of the pickup wires and that the solder has stuck to the copper. If an individual donut doesn't work, try swapping its two pickup winding connections.
5. With the batteries removed, check for solder bridges and joints that have not properly connected to their pads.

## Some tips

- you can find pin headers in rainbow colours online, it looks really cute
- you can use different coloured LEDs or mix them, just make sure you adjust the corresponding resistors if necessary
- you could even try blinky LEDs (check their voltage and current requirements, and again, the resistors)
- always dare to experiment! You may get away with fewer turns around the donuts, you may be able to use different toroids (they're available in different colours, too). With those two things there's not much you can break, it either works or doesn't (as long as you keep the programming wire and pickup windings connected as described above and don't short anything)
- you could also hide the ferrite donuts on the back with the other parts if you prefer a cleaner look, make that sweater yours ;)
- lastly: I'm always happy to swap (or just share) PCBs as long as I have them, just drop me an email (next congress where I'll be wandering around like a deranged NPC offering PCBs is 40c3)
