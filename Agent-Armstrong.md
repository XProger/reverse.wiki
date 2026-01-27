## Formats
### *.CC
King of the Jungle WAD (version 1)
| Size | Description |
| ---- | ----------- |
| 12   | "KotJCo01Dir " signature |
| 4 (N)   | Number of files |
| N * FILE_INFO | FILE_INFO |

Each FILE_INFO is a structure:
| Size | Description |
| ---- | ----------- |
| 16   | File name with extension |
| 4    | Offset to the file data (absolute) |
| 4    | Size of the file |

### *.BIN (Animation)
| Size | Description |
| ---- | ----------- |
| 4 (F)   | Number of animation frames |
| F * uint32 | Frame offsets relative to the offset value |
| 4 (P) | Number of palette colors (16 or 256) |
| P * uint16 | Palette colors |
| F * FRAME | Frames data |

FRAME structure
| Size | Description |
| ---- | ----------- |
| 1 (W)    | Width (0 = 256) |
| 1 (H)   | Height (0 = 256) |
| 1    | X-offset |
| 1    | Y-offset |
| W * H / (2 or 1) | Indexed image data (4- or 8-bit) |

### *.MOD (TODO)
3D model file
