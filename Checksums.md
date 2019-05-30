Serial ID page contains two checksums _CC_BASE_ and _CC_EXT_ which should be calculated after doing any changes in the code. These checksums are used to verify the integrity of the main transceiver code where declared configuration, vendor name, part number and serial number of transceiver.

Use menu **Edit - Verify checksum** to check values of _CC_BASE_ and _CC_EXT_ for the code. The fields in editor area will be **green** when checksums are correct and **red** when are not.

![](https://wiki.sfptotal.com/images/4/47/Sfptotal-wizard-1046-checksum-wrong.png)

For default, the software automatically checks these values when you making changes in the code. 
You can disable this feature with flag in menu **Edit - Autoset checksum**.

Use **Edit - Set checksums** or special button on general window to recalculate and set correct checksums for the code.

![](https://wiki.sfptotal.com/images/5/5f/Sfptotal-wizard-1046-checksum-menu.png)