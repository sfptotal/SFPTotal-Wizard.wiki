Most 10G and above transceivers are write-protected and require password entry to unlock Serial ID page for changes.

The software supports write to write-protected transceivers using a password (MSA SFF-8472). You can use passwords length 4 bytes. Password entry doing in hexadecimal format using uppercase letters (A - F) and numeric (0 - 9).

For example:
`00000000`
`00001011`
`AAABACAD`
`FFFFFFFF`


For default, the software doing the write without entry a password. To set up a password entry preferences  you should use menu **Control - Set a password**.

### Note