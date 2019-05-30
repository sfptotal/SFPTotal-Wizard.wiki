The software supports write operations to all available address spaces of transceivers.

> There are have read-only and write-protected areas in transceivers memory.  It's recommended you familiarize yourself with transceivers memory mapping in the [[Transceiver memory map]]



Follow next steps to do the write:

1. Connect a coding board to PC
1. Run SFPTotal Wizard
1. Select **Module type**
1. Select **Address table** for reading
1. Use menu **Control - Write to transceiver** or special button on general window.

When the software send write command, the coding board execute write sequence, then read the same area after write done and return read data to the software. 

The software compares written data and response after operation complete and shows the result.

If the data have been written without any error, the software show `WRITE OK` message in the operation log area. Result of the write will be shown on software's window. 

**WRITE FAIL**

This response means that write process was unsuccessful.  `WRITE FAIL` appears when you trying to write to write-protected transceiver or read-only area.

Get know how to do the [[Write code using a password]]