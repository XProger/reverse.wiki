## Formats

### CD.HED & CD.WAD
CD.HED contains the list of FILE_INFO structures, describes what CD.WAD file contains in sequence. App should read 6k CD.HED and loops until info.size is 0
| Size | Description |
| ---- | ----------- |
| N    | File name (null-terminated) |
| ALIGN4  | Padding to 4 bytes |
| 4    | Data offset |
| 4    | Data size |

### *.BIN (TODO)

### *.BMR
A simple RAW loading/title screen images, 512x240 16-bit 1555 color format (English, French, Italian, German variations)

### *.DAT (TODO)

### *.DEM (TODO)

### *.PAL (TODO)

### *.PSX (TODO)

### *.REL (TODO)

### *.RLE (TODO)

### *.TRG (TODO)



