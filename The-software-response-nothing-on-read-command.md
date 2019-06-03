This problem happens when the software does not receive a response as data string with required length 256 symbols.

As a rule, the problem appears when the software run on operating system placed in the software virtual machine. Virtual OS loses some data bytes which has send by the board to the mother OS. It doesn't depend on the board or SFPTotal software. The problem depends on specific of work virtual serial port driver and data transmission between mother OS and virtual machine.

For solving the problem, send following command to reduce a speed of data transmit by the board.

`USBDELAY=80`

Use menu **Tools - Display serial port data** to shown in the log area all data which the board returns to the software.