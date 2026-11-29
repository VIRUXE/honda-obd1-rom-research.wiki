**obd1-p28.xdf**, category [[P28 Firmware and Options|P28-Firmware-and-Options]]. Address `0x7E02` in `304stock.bin (ROM number 304)`.

| | |
|---|---|
| Shape | switch (00 off, FF on) |
| Units | on / off |
| How sure | Hand-named, read from the code |

Used only in test mode (60FB not zero): its bit 7 becomes flag 227h.5 (0x7DF4 to 0x7DFF), which otherwise comes from a strap input. With the flag set the high-cam ignition map is used at all engine speeds and the low-cam rows are taken from the low-cam rpm code (0x0A32, 0x0B71). Off in the factory ROM. Among the instructions (0x7E02) in the ROM with number 304.

## In the emulator

Changing it changed no output in the warm, cold, automatic and second warm drives.
