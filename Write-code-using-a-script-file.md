Some transceivers don't support MSA standards to implement write-protection functions. 

For example:
* The software returns WRITE OK but the transceiver doesn't save changes after power cycle
* Transceiver requires specific command after write to commit the changes
* Transceiver use unspecified address to apply the code changes
* Write algorithm has more than one instruction
* etc.

In that case you have to use SFPTotal Protocol instructions to build a script file and provide correct sequence for success write into transceiver.