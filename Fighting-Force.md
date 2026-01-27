## Formats
### *.WAD
| Size | Description |
| ---- | ----------- |
| 4    | Number of files (Big-Endian) |
| N * FILE_INFO | File table |

FILE_INFO
| Size | Description |
| ---- | ----------- |
| 16   | File name with extension |
| 4    | File data offset (absolute, Big-Endian) |

The file size is the delta between offsets. 

### *.ACH (TODO)
### *.ADT (TODO)
### *.DAT (TODO)
### *.DEM (TODO)
### *.MOD (TODO)
### *.MPD (TODO)
### *.PBL (TODO)
### *.PDT (TODO)
### *.PPL (TODO)
### *.CEL (TODO)