# Relic Chunky File
Relic chunky files are used to 

# File Structure
A Relic Chunky file has two parts:

1. File Header
2. File Data

# File Header (Version 1, 24 bytes)
|Offset|Bytes|Datatype|Name|Detail|
|---|---|---|---|---|
|0|12|char|MagicWord|"Relic Chunky"|
|12|4|Uint32|Signature|$001A0A0D|
|16|4|UInt32|Version|$00000001|
|20|4|UInt32|Platform|$00000001|

This is followed immediately by the Chunk data at byte 24

# File Header (Version 3)
11/FEB/2026-Unconfirmed

|Offset|Bytes|Datatype|Name|Detail|
|---|---|---|---|---|
|0|12|char|MagicWord|"Relic Chunky"|
|12|4|Uint32|Signature|$001A0A0D|
|16|4|UInt32|Version|$00000003|
|20|4|UInt32|Platform|$00000001|
|24|4|UInt32|Data_offsets||
|28|4|UInt32|Unknown-B||
|32|4|UInt32|Unknown-C||
|36|unknown|SRelicChunk|Chunks:[]||

This is followed immediately by the Chunk data.

# File Data

## Chunk
A Chunk has three Parts:

1. CHUNK HEADER - 20 bytes
2. NAME (Size defined in chunk header)
3. DATA (size defined in chunk header)

If KIND (in the chunk header) is FOLD, then the data contains a series of children chunks, each with their own header, name and data. This creates
a tree of FOLD and DATA objects.

## Chunk Header (20 bytes)
|Offset|Bytes|Datatype|Name|Detail|
|---|---|---|---|---|
|0|4|char|Kind|"DATA" or "FOLD"| 
|4|4|char|Type|Chunk Type ID)
|8|4|UInt32|Version||
|12|4|UInt32|Data_size||
|16|4|UInt32|Name_size||
|20|name_size|char|||
|-|data_size|binary|||

By convention, a Chunk is identified as KIND TYPE "v" VERSION, for example: DATAHMAPv2004

# Chunk DATA Types
The following chunks are known:

## DATAHREFv????, Height Map
|Offset|Bytes|Datatype|Name|Detail|
|---|---|---|---|---|
|0|4|int|gridW|Width of grid|
|4|4|int|gridH|Height of grid|
|8|gridW*gridyH|Byte[]|grid|Grid daya|

# Chunk FOLD types

## FOLDSCENv????, Scenario


