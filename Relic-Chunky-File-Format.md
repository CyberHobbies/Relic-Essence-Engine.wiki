
File Structure
* File Header
* File Data

File Header (Version 1)
|Offset|Bytes|Datatype|||
Signature:char[12] ="Relic Chunky"
Signature2:UInt32 = $001A0A0D
Version:UInt32 = (Always $00000001)
Platform:UInt32 = (Always $00000001)
This is followed immediately by the chunk data at byte 24

File Header (Version 3)



