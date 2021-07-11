## Basic System Exclusive Syntax

|   |   | 
|:-:|:--|
|0xF0|Start of System Exclusive|
|0x7d|Manufacturer ID|
|0x07|Device ID 1|
|0x1a|Device ID 2|
|cmd|See [Command Types](#Command-Types)|
|param|Parameter for the command, 0 if not need|
|data|Data block for the command when the command has data|
|checksum|8 bytes of crc32 checksum of all previous data|
|0xF7|End of System Exclusive|  
  
## Command Types

### Data Request Commands
|   |   |
|:-:|:--|
|0x40|Bank. Param sets the bank.<br>The Nava will transmit the requested bank in 4 parts.|
|0x41|Pattern. Param sets the pattern.|
|0x42|Track. Param set the track.|
|0z43|Config. Param not used.|
|0x44|Levels. Param not used.|
|0x45|Full Dump. Param not used.<br>The Nava will respond by first sending all individual banks<br>followed by all individual tracks and ending with a config dump.|
|0x46|All Banks. Param not used.<br>Request transmission of all bank data as bank dumps.|
|0x47|All Tracks. Param not used.<br>Request transmission of all track data as track dumps.|
|0x48|Ack. Transmitted by the Nava after receiving a data dump.|

### Data Dump Commands
|   |   |
|:-:|:--|
|0x00|Bank dump. Param is set to the Bank number and bank part.|
|0x01|Pattern dump. Param is set to the pattern number.|
|0x02|Track dump. Param is set to the track number.|
|0x03|Config dump. Param is 0|
|0x04|Levels dump. Param is 0|

