It's a minimized version of the Atom-BBC-I/O ports board. This board has:

* Atom printerport with 8th printer bit selection
* PL8 connector (for RTC or Econet adapter)
* BBC compatible user port
* Two 1MHz bus ports
* Power connectors for the 1MHz peripherals

The board is completely without programmable parts (only two 74LS138 for decoding) and no SMD parts. So it's easy to build. There are several jumpers on the board:

[*] BLK0 / BLKB jumper: the Atom 2k15 has a BLKB signal on the expansion connector while the standard Atom and FPGAtom (Atom2k18) have a BLK0 signal. With this jumper you can select whether there is a BLK0 or BLKB. In case of BLKB you can leave out U1. I intended to have the FPGAtom also with a BLKB signal but it happens to have a BLK0. This might change for my Atom as I intended to use BLKB for simpler decoding logic in the I/O space.
[*] nPGFC/nPGFD jumpers: each 1 MHz bus can have it's own address space. With these jumpers you can select the 256 byte I/O blocks for each bus. Due to the construction it is not possible to select the same address space for PGFC and PGFD on one bus, however it is possible and allowed to assign the same address space to both buses.
[*] nPGB4 jumper: the selects a 256 byte I/O block for the PL4 connector (it is called P1 on the board). You can assign the same I/O block as the 1 MHz bus but this is not recommended.
[*] 8th printer bit selection: you can tie the 8th printer bit to a fixed high or low level but you can also connect it to CB2 so the 8th printer bit can be controlled by your software.

The board has four power connectors: each 1 MHz bus has it's own power connector. The third power connector is for the main power input and with a suitable cable you can feed the Atom from this board. Please take notice that this board is not powered by the Atom! (The Atom-BBC-ports board was powered by the Atom but the voltage went down to almost critical values).

I have chosen not to use a cable between the Atom and this board but plug it directly into PL6/7. However, three power connectors will clash with the VGA connector on the FPGAtom. That's why I mounted those three to the solder side of the board. I tested the 1 MHz bus with the 1MHz bus FPGA adapter (Mandelbrot) and the BeebOPL board. Both board worked (although I must have another look at the software for the BeebOPL board because it skipped some notes while playing the Angry Birds tune).

For support please use the StarDot forum: https://stardot.org.uk/forums/viewtopic.php?f=44&t=17721