=TBD=

# Descriptor types
* [SOLID](#solid)
* [SOLIDORIENTED](#solidoriented)
* [SOLIDROTATED](#solidrotated)
* [SOLIDDATA](#soliddata)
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
* [ITEMDATA](#itemdata)
* [ITEMDATAORIENTED](#itemdataoriented)
* [ITEMDATAFILL](#itemdatafill)
* ITEMDATATALLORIENTED
* [MULTIITEMDATA](#multiitemdata)
* [STAIR](#stair)
* [FENCE](#fence)
* [WALLDATA](#walldata)
* [FENCEGATE](#fencegate)
* [MUSHROOM](#mushroom)
* [CHEST](#chest)
* [RAIL](#rail)
* [RAILPOWERED](#railpowered)
* [PANEDATA](#panedata)
* [DOOR](#door)
* [TRAPDOOR](#trapdoor)
* [TORCH](#torch)
* [ONWALLPARTIAL](#onwallpartialfill)
* [ONWALLPARTIALFILL](#onwallpartialfill)
* [WIRE](#wire)
* [BITANCHOR](#bitanchor)
* [STEM](#stem)
* LEVER
* SIGNPOST
* [SPECIAL](#special)

Below is description of these types in detail.
## General
### SOLID
> `blockId SOLID faceTexture`

> `blockId SOLID WTexture STexture UTexture`

### SOLIDORIENTED
> `blockId SOLIDORIENTED Nindex Sindex Windex Eindex frontTexture sideTexture topTexture`

### SOLIDROTATED
> `blockId SOLIDROTATED topTexture sideTexture bottomTexture`

### SOLIDDATA
> `blockId SOLIDDATA faceTexture1 faceTexture2 ... faceTextureN`

### ITEMDATA
Creates two polygon crossed together with specified face texture. Used for grass, wheat, small mushroom, cobweb.
> `blockId ITEMDATA faceTexture1 faceTexture2 ... faceTextureN`

### ITEMDATAORIENTED
> `blockId ITEMDATA Nindex Sindex Windex Eindex faceTexture1 faceTexture2 ... faceTextureN`

### ITEMDATAFILL
> `blockId ITEMDATAFILL fillSize faceTexture1 faceTexture2 ... faceTextureFillSize`

### MULTIITEMDATA
Creates multiple polygons crossed together with specified face texture. Used for carrots, potatoes, nether wart.
> `blockId MULTIITEMDATA faceTexture1 faceTexture2 ... faceTextureN`

### STAIR
> `blockId STAIR faceTexture`

> `blockId STAIR sideTexture topTexture`

> `blockId STAIR sideTexture topTexture bottomTexture`

### ONWALLPARTIALFILL
Currently used for ladders, buttons, wall signs, tripwire hooks.
> `blockId ONWALLPARTIALFILL Nindex Sindex Windex Eindex baseTexture topCutoff bottomCutoff leftCutoff rightCutoff`

### PANEDATA
Currently used for iron bars, glass panes of differing colors. Also generates all possible connections.
> `blockId PANEDATA baseTexture1 baseTexture2 ... baseTextureN`

## Specific
### BITANCHOR
Draws combination of faces anchored on different sides of the block for each data bit. Used for vines.
> `blockId BITANCHOR faceTexture`

### CHEST
For single chests only (like ender chest):
> `blockId CHEST /singleTexture` 

For chests, that can connect and form double chest:
> `blockId CHEST /singleTexture /doubleTexture`

### DOOR
> `blockId DOOR lowerTexture upperTexture`

### FENCE
Case for fences.
> `blockId FENCE baseTexture`

### FENCEGATE
> `blockId FENCEGATE baseTexture`

### MUSHROOM
Like... giant mushroom.
> `blockId MUSHROOM undercapTexture stemTexture capTexture`

### RAIL
> `blockId railTexture`

### RAILPOWERED
> `blockId railTexture poweredTexture`

### STEM
> `blockId disconnectedTextureSeriesName connectedTextureSeriesName`

### TORCH
> `blockId TORCH torchTexture`

### TRAPDOOR
> `blockId TRAPDOOR baseTexture`

### WALLDATA
Case for cobblestone/mossy walls.
> `blockId WALLDATA baseTexture1 baseTexture2 ... baseTextureN`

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