The GoodWatch30 is the fifth radio model, whose band coverage has been
extended to either 300-550MHz or 300-950MHz by dropping the bandpass
filter of the [[GoodWatch22]] and replacing it with low-pass filtering and
a separate balun.  Its firmware is stable and ready for daily wear,
with three years of battery life when the radio is off.

Adjustments include better ground via stitching and clearer silkscreen
text, but the schematic and BOM have changed significantly from the
prior series.  While a wire to the metal watchband will be used in 

[[photos/goodwatch30.jpg]]

## Assembly

All parts are assembled as described in the schematic, except the chip
antenna, which cannot fit between the PCB and the LCD.  We are
currently experimenting with using the watchband as a random wire
antenna by running a wire-wrap wire around the PCB and out through the
watch case.

Assembly is a bit easier than older models, except that hot air is
required for U3, the Anaren balun.

See the [[BootStrapLoader]] or [[JTAG]] page for flashing and testing
instructions.

[[photos/goodwatch30pcb.jpg]]

## Schematic

[[schematics/goodwatch30.png]]

Schematics are available as
[goodwatch30.pdf](schematics/goodwatch30.pdf).  A BOM, Kicad files,
and Gerbers are available within the Git repository.
