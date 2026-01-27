## Formats
### *.CC
King of the Jungle WAD (version 1)
| Size | Description |
| ---- | ----------- |
| 12   | "KotJCo01Dir " signature |
| 4    | Number of files |
| N * FILE_ENTRY | FILE_ENTRY |

Each FILE_ENTRY is a structure:
| Size | Description |
| ---- | ----------- |
| 16   | File name with extension |
| 4    | Offset to the file data in CC |
| 4    | Size of the file |

### *.BIN (Animation)
| Size | Description |
| ---- | ----------- |
| 4    | Number of animation frames |
| N * uint32 | Frame offsets relative to the offset value |
| 4 | Number of palette colors (16 or 256) |
| N * uint16 | Palette colors |
| N * FRAME | Frames data |

FRAME structure
| Size | Description |
| ---- | ----------- |
| 1    | Width (0 = 256) |
| 1    | Height (0 = 256) |
| 1    | X-offset |
| 1    | Y-offset |
| N    | Indexed image data (4- or 8-bit) |

### *.MOD (TODO)
3D model file
