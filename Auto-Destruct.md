## Formats

### DATA1.NSF
Video RAM blob, 704x512 16-bpp, located at 320x0 in VRAM

### DATA2.NSF
SPU RAM blob, contains a list of VAG samples in the format:
| Size | Description |
| ---- | ----------- |
| 4    | The size of VAG sample in 32-bit words |
| 4    | "VAGp" signature |
| 4    | Version |
| 4    | Reserved |
| 4    | Data size (doesn't match to the sample size above, ignore it) |
| 4    | Sample Frequency in Big-Endian |
| 12   | Reserved |
| 16   | Sample name |
| N    | ADPCM data, ends with a specific END flag in the block info |

### DATA2.NSF (TODO)
Main RAM, should contain map objects, geometry, links to VRAM tpages and cluts

### *.MIS (TODO)
Mission script

### SPEECH.LEN (TODO)
### XA2INT.INX (TODO)
