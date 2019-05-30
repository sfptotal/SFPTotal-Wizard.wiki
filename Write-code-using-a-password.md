Most 10G and above transceivers are write-protected and require password entry to unlock Serial ID page for changes.

The software supports write to write-protected transceivers using a password (MSA SFF-8472). You can use passwords length 4 bytes. Password entry doing in hexadecimal format using uppercase letters (A - F) and numeric (0 - 9).

For example:
`00000000`
`00001011`
`AAABACAD`
`FFFFFFFF`

For default, the software doing the write without entry a password. To set up a password entry preferences  you have to use menu **Control - Set a password**.

![](https://wiki.sfptotal.com/images/b/b6/Sfptotal-wizard-1046-set-password.png)

Set flag **Entering the password before writing data** and set password entry preferences to activate the function.

Standart preferences for coding SFP and SFP+ transceivers:
* Table address: `A2`
* Password address: `7B`

Standart preferences for coding XFP and QSFP transceivers:
* Table address: `A0`
* Password address: `7B`

![](https://wiki.sfptotal.com/images/7/75/Sfptotal-wizard-1046-password-settings.png)

Use **SAVE** button to apply the preferences or press Cancel.

After set password entry preferences, the software will do the write using a password when you press write button as it works for [[Write code]]

### Note
* If you used scripts before this, there is need to reset script preferences with menu Control - Write using a script - Reset script