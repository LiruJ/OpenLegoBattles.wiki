# Overview
The MAPTERR format holds the terrain data of a tilemap along with information about unit and pickup placements.

Note that these files are usually compressed, check the [COMP File Type](https://github.com/LiruJ/OpenLegoBattles/wiki/COMP-File-Type) for more information.

# Layout
## Header
| Offset | Length | Name | Description |
| ------ | ------ | ---- | ----------- |
| 0x00 | 0x06 | Magic ID | #MAPTERR (0x5252455450414D) |
| 0x06 | 0x01 | Width | Width of the tilemap in tiles |
| 0x07 | 0x01 | Height | Height of the tilemap in tiles |
| 0x08 | 0x01 | Tile width? | How many sub-tiles wide a tile is. Always 3 |
| 0x09 | 0x01 | Tile height? | How many sub-tiles high a tile is. Always 2 |
| 0x0A | ... | Tileset name | Null-terminated string of the tileset name |

The next few bytes are then 0x0 until offset 0x2B, where map data starts.

## Tile data
There are a total of 3 data layers to each map.
* Tile types
* Unknown (maybe collisions?)
* Unknown

| Offset | Length | Name | Description |
| ------ | ------ | ---- | ----------- |
| 0x00 | Width * Height | Map data | A collection of bytes, each one being a tile |

## Trees
Directly following the third data layer, the trees are stored in a collection of strips. This can be imagined as a brush, every strip defines a distance for the brush to move, and the brush alternates between being down (placing trees) and up (not placing trees). As these are collections of bytes, the maximum size a strip can be is 255, but a strip of 0 can be used to get around this limitation. The first strip is the brush being up (not placing trees). 

| Offset | Length | Name | Description |
| ------ | ------ | ---- | ----------- |
| 0x00 | 0x02 | Strip count | The number of tree strips in the collection |
| 0x02 | Strip count | Strips | Each byte is a strip of trees or empty spaces |

## Detail data
Each index in this data refers to a block within a [Block Palette](https://github.com/LiruJ/OpenLegoBattles/wiki/Block-Palette-File-Type), with each map (except the test map) defining its own separate block palette file, and each tileset having its own too. These two files are combined to create the entire palette for the map.

| Offset | Length | Name | Description |
| ------ | ------ | ---- | ----------- |
| 0x00 | Width * Height * 2 | Data | An array of 16 bit integers which each one representing a tile |

## Entities
WIP