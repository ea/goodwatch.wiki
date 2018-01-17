The GoodWatch is a replacement PCB for Casio's CA53 series of
calculator watches, based around the CC430F6137 chip from Texas
Instruments.  This is the same chip that was used in the Chronos
family of watches from TI, but we hope adoption will improve with a
more comfortable and stylish casing.

It is not yet functional, but we hope to have a watch suitable for
daily use by the end of 2017.  We do not plan to offer them for sale.


## Casings

Our board was first designed for the Casio CA-53W, which is a black
watch with a rubber band.

## Hardware

Hardware is designed in Kicad as a two-layer PCB for rigid
manufacturing on 0.024" FR04 with silver immersion.  The CPU is QFN
and components are quite small to fit the size of Casio's design, so
hand soldering is only for experienced electronics hobbyists.

The CC430F6137 CPU contains a built in LCD controller and sub-GHz
radio.  We use most segments of the LCD and all buttons of the keypad
and side buttons.  We expect battery life on the order of years, so
long as the radio is used sparingly.

The radio is not functional in the GoodWatch10 series but will be
enabled in the GW20, tuned to the 70cm amateur band.  For power
reasons, the radio will be used for rare transmissions but not for
idle reception.


## Firmware

Firmware has not yet been written, but we expect to write fresh
firmware from scratch rather than port the OpenChronos framework that
was popular for the TI Chronos watch.

Our calculator will use RPN notation, rather than the infix notation
of Casio's design.

## Host Software

A host-side emulator will be written, as well as some sort of wireless
bootloader, when time allows.

