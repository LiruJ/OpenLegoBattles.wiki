# Overview
The COMP format splits a file into multiple chunks which are individually compressed. These files are then like any other NDS file.

# Layout
## Header
| Offset | Length | Name | Description |
| ------ | ------ | ---- | ----------- |
| 0x00 | 0x4 | Magic ID | #PMOC (0x434F4D50) |
| 0x04 | 0x4 | Size | Total uncompressed file size |
| 0x08 | 0x4 | Count | Number of compressed chunks |
| 0x0C | 0x5 | Largest size | Size of largest compressed run |
| 0x10 | ... | Chunk sizes | An array of unsigned 32-bit integers denoting the number of bytes in each chunk |
| ... | ... | Data | Compressed chunks |

## Chunk
| Offset | Length | Name | Description |
| ------ | ------ | ---- | ----------- |
| 0x0 | 0x1 | Type | Type of compression used, see notes |
| 0x1 | ... | Data | Compressed data |

# Notes
The first byte of a compressed chunk denotes what type of compression it uses.
| Value | Type |
| ----- | ---- |
| 0x0 (0) | Uncompressed |
| 0x11 (17) | LZX |

# Credits
Special thanks to Garhoogin for decoding this format.