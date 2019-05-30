Since version 1.0.4.6 the software supports automatic back up function for all available pages of transceiver before doing operations read or write.

Set flag in menu `Control - Back up transceiver automatically` to activate the feature.

The software will do the reading transceiver memory and save the dump of available pages to folder `./backup/` when you read or write anything. The dump file will be named using Vendor name, Part number, Serial number and SHA1 hash of Serial ID page  the module.