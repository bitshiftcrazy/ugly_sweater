# Ugly Sweater: A Festive Byte of Core Rope Memory

<p align="center">
  <img src="assets/sweater_byte_close.jpg" width="65%" alt="Assembled core rope memory sweater">
  <br>
  <em>The finished byte of core rope memory: you may want to remove flux residues for yours....</em>
</p>

## Introduction

This project is a (ugly) Christmas sweater-shaped PCB (printed circuit board) that is both a miniature weaving loom and, well, eight bits of core rope memory.
It's supposed to combine textile crafts with exploring a wonderful chapter of Computing History. And it's a completely hand-solderable (and weave-able) kit so I have something geeky to gift to friends and random cool people on the internet.

The inspiration for this project was found in early read-only memory technologies. The most famous implementation of [core rope memory](https://en.wikipedia.org/wiki/Core_rope_memory) is probably the one in the Apollo Guidance Computer. A little more sophisticated than this sweater here, information for it was physically encoded by routing wires through or around magnetic cores. Because the insanely skilled artisans who wove the memory were predominantly women, it was also referred to as LOL: Little Old Lady memory.

In this simplified sweater version, each ferrite donut (yes, I know it's called toroid) represents one bit. A programming wire is woven through or around a donut, and eight LEDs display the corresponding binary pattern. The entire circuit works without a microcontroller and of course also without firmware or software.

I did my best to design it as a beginner-friendly soldering and weaving kit that hopefully helps making this lovely intersection of crafts and computing more tangible, accessible and, well, weavable.
And no, it does not use a 555, for ideological reasons (I mean that, the only reason I did not use a 555 is solely to fuck with the internet).

More detailed rambling on the historical background, development and electrical design will follow in a blog post soon.

## Electrical Concept

The full schematics can be found [here](ugly_sweater.pdf).

The circuit realises the eight bits of core rope memory with inductive coupling. Information is "stored" through the physical routing of a programming wire, and is read continuously by hardware-only circuitry. So unlike the more commonly known magnetic core memory, bits are not represented by the magnetic state of the ferrite cores themselves, but just by the arrangement of that wire and whether it goes through a ferrite donut (1) or around (0). Pretty neat for a weaving kit.

### Excitation

Due to ideological reasons the sweater uses a Schmitt-trigger inverter (SN74HC14N) as an RC oscillator that generates a periodic signal. This signal drives a MOSFET, which in turn repeatedly switches the current through the programming wire that is shared by all our donuts.

And the resulting changes in current make it possible to read the encoded information in the wire through electromagnetic induction.

### Encoding Information

<p align="center">
  <img src="assets/sweater_byte_done.jpg" width="55%" alt="Programmed binary pattern">
</p>

Each of our bits is one ferrite donut with pickup winding, meaning wire wound around it. When the programming wire goes through a donut, the arrangement basically forms a small transformer, and the programming wire acts as single-turn primary winding, the pickup winding as its secondary.

The current changes through the programming wire induce voltage pulses into the pickup winding.

If the programming wire goes around the donut, this coupling is (mostly) gone.

This means we can encode binary information in our donuts by either leading the programming wire through or around a donut, 1 or 0.

### Reading Memory

<p align="center">
  <img src="assets/sweater_single_bits.jpg" width="85%" alt="Individual readout of all eight bits">
  <br>
  <em>I spare you all 256 sweater byte states.</em>
</p>

Each donut pickup winding is connected to a detector circuit that consists of a Schottky diode and an RC network, which converts the voltage pulses into stable-ish voltage.

Two LM339N quad comparators compare the eight voltages against a reference voltage and so to say translate the analogue signals into binary. Each comparator controls an LED that visually represents our bit (0 off, 1 on).

So in total our LEDs display one byte physically woven in the programming wire donut arrangement.

And since the information is stored in just the wire arrangement rather than a magnetic state, no power is needed to retain the stored information. Reprogramming the memory is just changing the wire routing.

In the case of this sweater kit this also means the implementation is not quite as read-only as its historical references: you can do it live by moving the programming wire around with the sweater turned on.

## Bill of Materials

<p align="center">
  <img src="assets/sweater_byte_back.jpg" width="60%" alt="Populated back of the PCB">
  <br>
  <em>Component side of the fully assembled byte.</em>
</p>

See [BOM.csv](BOM.csv) for details.
The following list is for the full byte (and the links are just meant as suggestion/assistance, buy whatever and wherever you want). You can assemble just a Nibble (4 Bit), too, see [assembly.md](assembly.md).

### PCB Components

| Quantity | Component | Specification | Reference |
| ---: | --- | --- | --- |
| 3 | Ceramic capacitor | 100 nF | C1–C3 |
| 8 | Ceramic capacitor | 1 nF | C4–C11 |
| 1 | Electrolytic capacitor | 1 µF | C12 |
| 1 | Electrolytic capacitor | 10 µF | C13 |
| 9 | Schottky diode | [BAT85](https://www.mouser.de/en/ProductDetail/78-BAT85S) | D1–D9 |
| 8 | LED | 5 mm, colour of choice | D10–D17 |
| 2 | Quad comparator | [LM339N](https://www.mouser.de/en/ProductDetail/595-LM339N), DIP-14 | IC1, IC3 |
| 1 | Schmitt-trigger inverter | [SN74HC14N](https://www.mouser.de/en/ProductDetail/595-SN74HC14N), DIP-14 | IC2 |
| 1 | Male pin header (optional) | 1×2, 2.54 mm | J1 |
| 2 | Female pin header | 1×1, 2.54 mm | J2, J3 |
| 4 | Female pin header | 1×4, 2.54 mm | J6–J9 |
| 1 | N-channel MOSFET | [2N7000](https://www.mouser.de/en/ProductDetail/512-2N7000D74Z), TO-92 | Q1 |
| 9 | Resistor | 1 MΩ | R1–R8, R22 |
| 8 | Resistor | 2 kΩ | R9–R16 |
| 1 | Resistor | 2.2 kΩ | R17 |
| 1 | Resistor | 100 kΩ | R18 |
| 1 | Resistor | 10 kΩ | R19 |
| 1 | Resistor | 150 Ω | R20 |
| 1 | Resistor | 220 Ω | R21 |
| 1 | SPDT slide switch | [OS102011MA1QN1](https://www.mouser.de/en/ProductDetail/611-OS102011MA1QN1), right-angle | SW1 |

Resistor tolerances and such are really not that important here, I mixed whatever I had at home, too, and it works just fine.

### Additional Materials

| Quantity | Component | Specification |
| ---: | --- | --- |
| 1 | Printed circuit board | See fabrication files |
| 8 | Ferrite toroid | [TDK B64290L44X830](https://www.mouser.de/en/ProductDetail/871-B64290L44X830), N30 |
| 3 | IC socket (optional) | DIP-14 |
| 18 | Individual male header pins | 2.54 mm, for the pickup windings and programming wire |
| — | Enamelled copper wire | 0.32 mm (28 AWG), for the pickup windings |
| — | Programming wire | For encoding the memory |
| — | Weaving yarn | Colours of choice |
| — | Cotton warp yarn | For setting up the loom |
| — | Sewing thread | For attaching the donuts |
| 1 | 3x AA Battery holder | 4.5 V supply |
| 3 | AA batteries | 1.5 V each |

All PCB components are through-hole.

Detailed assembly, core winding and weaving instructions can be found
in [assembly.md](assembly.md).

## PCB Fabrication

<p align="center">
  <img src="assets/sweater_front.jpg" width="45%" alt="PCB front">
  <img src="assets/sweater_back.jpg" width="45%" alt="PCB back">
  <br>
<em>Some of the quotes on silkscreen are from the
<a href="https://www.ibiblio.org/apollo/listings/Luminary099/THE_LUNAR_LANDING.agc.html">AGC's Luminary software</a>.</em>
</p>

The [zipped Gerber files](fabrication/ugly_sweater_gerbers.zip)
are what you need for PCB fabrication.
See the [assembly instructions](assembly.md) for details on how
to upload them to a fab.

## Assembly

See [assembly.md](assembly.md).

Or (if you already have the board) for graphical instructions, the [assembly and operating manual](ugly_sweater_manual.pdf)

## License

This project is open hardware, licensed under the CERN Open Hardware
Licence Version 2 - Strongly Reciprocal (CERN-OHL-S v2).

See [LICENSE](LICENSE) for the full licence text.

The [assembly and operating manual](ugly_sweater_manual.pdf)
is licensed under the [Creative Commons Attribution 4.0 International
licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

Third-party photographs and historical materials retain their
respective copyright and licensing status.

Copyright (c) 2026 miss.molerat.
