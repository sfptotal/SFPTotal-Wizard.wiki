Some transceivers don't support MSA standards to implement write-protection functions. Therefore, it is not possible to write to the module, even when the password is well known.

For example:
* The software returns WRITE OK but the transceiver doesn't save changes after power cycle
* Transceiver requires specific command after write to commit the changes
* Transceiver use unspecified address to apply the code changes
* Programmer returns QERR on write operations
* Vendor algorithm require more than two operations

In that case you have to build a script file and provide correct sequence for success write into transceiver.

### What is a script?

Scripts are a special mechanism that do the sequential transmission of instructions to programmer which execute commands for writing and reading code from the transceiver's memory. Scripts are used in the case when it is necessary to implement a specific transceiver programming mechanism, the writing algorithm in which differs from the standard and requires a number of special actions to successfully save the code changes in the transceiver's memory.

The script is a text file, in which each individual instruction begins on a new line. Instructions (commands) are implemented based on the SFPTotal command protocol in accordance with the device version.

Example:

`w2A2007B0311223344`

`w2A000007F{00;7F}`

`w2A2007F0080`

`w2A200FF0001`

`PAUSE`

`R2A000007F`

### How to use?

Use menu  **Control - Write using a script - Select a script file** to upload a script. The uploaded script will be used for doing write operation when you press write button.

Use menu **Control - Write using a script - Reset script** to reset a script.