=TBD=

# Descriptor types
## General
### SOLID
> `blockId SOLID faceTexture`

> `blockId SOLID WTexture STexture UTexture`

### SOLIDORIENTED
> `blockId SOLIDORIENTED Nbit Sbit Wbit Ebit frontTexture sideTexture topTexture`

### SOLIDROTATED
> `blockId SOLIDROTATED topTexture sideTexture bottomTexture`

### SOLIDDATA
> `blockId SOLIDDATA faceTexture1 faceTexture2 ... faceTexture16`

## Specific
### FENCEGATE
> `blockId FENCEGATE baseTexture`

### TRAPDOOR
> `blockId TRAPDOOR baseTexture`

### TORCH
> `blockId TORCH torchTexture`

### WIRE
> `blockId WIRE wireTexture`

> `blockId WIRE wireTexture wireCrossingTexture`

## Special cases
#### SPECIAL
> Beacon:
> `138 SPECIAL heartTexture standTexture casingBlockId`

> Anvil:
> `145 SPECIAL baseTexture topTexture topSlightlyDamagedTexture topVeryDamagedTexture`