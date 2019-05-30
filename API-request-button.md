You can use **API request** button to handle the code, import results and write-instructions from custom HTTP server.

POST Fields: `code=0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000&module_type=1&table=A0&offset=00`

> * `code` - the code from editor area (256 symbols as eq. of 128 bytes)
> * `module_type` - selected module type (0 - GBIC, 1 - SFP, 2 - SFP+, 3 - XFP, 4 - QSFP)
> * `table` - address table (example: A0, A2)
> * `offset`- offset for code fragment (example: 00, 80)
