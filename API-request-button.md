You can use **API request** button to handle the code, import results and write-instructions from custom HTTP server.

POST fields: `code=0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000&module_type=1&table=A0&offset=00`

 * `code` - the code from editor area (256 symbols as eq. of 128 bytes)
 * `module_type` - selected module type (0 - GBIC, 1 - SFP, 2 - SFP+, 3 - XFP, 4 - QSFP)
 * `table` - address table (example: A0, A2)
 * `offset`- offset for code fragment (example: 00, 80)

Server response:

`{"status":1,"script":"R1A000007F\r\nW1A000007F{00;7F}\r\n","message":"","code":"0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000","module_type":"1","table":"A0","offset":"00"}`

The response have to contain JSON string with follow required parameters:

* `status`    - handling status. 1 - do the import and execute script instructions, 0 - show result without import code
* `script`     - list of instructions based on SFPTotal Protocol
* `message`     - message text; shows when status=0
* `code`       - returned code; required length 256 symbols as eq. of 128 bytes
* `module_type` - selected module type (0 - GBIC, 1 - SFP, 2 - SFP+, 3 - XFP, 4 - QSFP)
* `table` - address table (example: A0, A2)
* `offset`- offset for code fragment (example: 00, 80)

When `status=1`, the software doing import responced code to editor area and doing the script instructions.

When `status=0`, the software show `message` text. This mode could be used when you need to validate the code using custom script placed on HTTP server and get a text message about results.