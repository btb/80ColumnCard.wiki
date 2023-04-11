## RAM
U10 is designed to use a 6116 Static RAM chip, however there are multiple overlapping footprints available on the board in order for you to just use whatever is easiest for you to obtain. Consult the interactive BOM if you're not sure how to place the chip. Many larger chips however have the A11 pin where the 6116 has the /WE pin, so you'll have to cut and then re-solder the X21 jumper accordingly.

## ROM
U3 and U20 can take multiple sizes of EPROM to accommodate whatever you have available. The data needs to be put in the uppermost address space.
