## Sysex Header

|   |   | 
|:-:|:-:|
|0xF0|Start of System Excluse|
|0x7d|Manufacturer ID|
|0x07|Device ID 1|
|0x1a|Device ID 2|
|cmd|See [Command Types](Command-Types)|
|param|Parameter for the command, 0 if not need|
|data|Data block for the command when the command has data|
|checksum|8 bytes of crc32 checksum|
|0xF7|End of System Exclusive|  
  
## Command Types
