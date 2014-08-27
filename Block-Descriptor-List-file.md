=TBD=

# Descriptor types
* [SOLID](#solid)
* [SOLIDORIENTED](#solidoriented)
* SOLIDROTATED
* SOLIDDATA
* SOLIDDATAFILL
* SOLIDDATATRUNK
* SOLIDDATATRUNKROTATED
* SOLIDOBSTRUCTED
* SOLIDPARTIAL
* SOLIDDATAPARTIAL
* SOLIDDATAPARTIALFILL
* SOLIDTRANSPARENT
* SLABDATA
* SLABDATATRUNK
* ITEMDATA
* ITEMDATAORIENTED
* ITEMDATAFILL
* ITEMDATATALLORIENTED
* MULTIITEMDATA
* [STAIR](#stair)
* FENCE
* WALLDATA
* FENCEGATE
* MUSHROOM
* CHEST
* RAIL
* RAILPOWERED
* PANEDATA
* DOOR
* TRAPDOOR
* TORCH
* ONWALLPARTIAL
* ONWALLPARTIALFILL
* WIRE
* BITANCHOR
* STEM
* LEVER
* SIGNPOST
* SPECIAL

Below is description of these types in detail.
## General
### SOLID
> `blockId SOLID faceTexture`

> `blockId SOLID WTexture STexture UTexture`

### SOLIDORIENTED
> `blockId SOLIDORIENTED Nbit Sbit Wbit Ebit frontTexture sideTexture topTexture`

### SOLIDROTATED
> `blockId SOLIDROTATED topTexture sideTexture bottomTexture`

### SOLIDDATA
> `blockId SOLIDDATA faceTexture1 faceTexture2 ... faceTextureN`

### STAIR
> `blockId faceTexture`

> `blockId sideTexture topTexture`

> `blockId sideTexture topTexture bottomTexture`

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
### SPECIAL
> Water:
> `8 SPECIAL waterTexture`

> Lava:
> `10 SPECIAL lavaTexture`

> Bed:
> `26 SPECIAL feetEndTexture feetSideTexture feetTopTexture headEndTexture headSideTexture headTopTexture`

> Brewing Stand:
> `117 SPECIAL standBaseTexture brewingStandTexture`

> Cauldron:
> `118 SPECIAL sideTexture liquidTexture`

> Dragon Egg:
> `122 SPECIAL dragonEggTexture`

> Beacon:
> `138 SPECIAL heartTexture standTexture casingBlockId`

> Flower Pot:
> `140 SPECIAL potTexture fillerTexture itemTexture1 itemTexture2 ... itemTextureN`

> Anvil:
> `145 SPECIAL baseTexture topTexture topSlightlyDamagedTexture topVeryDamagedTexture`

> Hopper
> `154 SPECIAL sideTexture insideTexture topTexture`