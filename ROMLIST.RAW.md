File is in HEX, use a hex editor such as [HxD](https://mh-nexus.de/en/hxd/) to edit

Set "Bytes per row" to 6

First four bytes are the code off the cart (e.g. **AXVP** for AGB-**AXVP**-AUS)

Next byte is save type as per below Save Type table

and the last byte is the file size as per below Rom Size table

### Save Type
| Save Type | Hex  |
| :-------- | :--: |
| NoSave    | 0x32 |
| Flash1M   | 0x35 |
| Flash512K | 0x34 |
| EEPROM4   | 0x30 |
| EEPROM64  | 0x31 |
| SRAM      | 0x33 |
| All       | 0xFF |

### Rom Size
| Rom Size  | Hex  |
| :-------- | :--: |
| ROM32Mb   | 0x33 |
| ROM16Mb   | 0x32 |
| ROM8Mb    | 0x31 |
| ROM4Mb    | 0x30 |
| ROM2Mb    | 0x35 |
| ROM1Mb    | 0x34 |
| ROM256Kb  | 0x36 |
| ROM128Kb  | 0x37 |
| ROM512Kb  | 0x38 |

**Example**

    41 58 56 50 35 32  AXVP52 - Is cart AXVP with a save type of Flash1M and a rom type of ROM16Mb
    41 50 43 50 32 30  APCP20 - Is cart APCP with a save type of NoSave and a rom type of ROM4Mb
    
