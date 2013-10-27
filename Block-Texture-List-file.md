File _blocktextures.list_ is used to list textures, that are required for pigmap to build block tiles. It also complements [Block Descriptor List file](https://github.com/akudeukie/pigmap/wiki/Block-Descriptor-List-file).

File is processed sequentially, line by line. Where each line is either a _comment_ ( `#` ), a _directory directive_, _texture_ or _directive_.

File and listed inside textures are loaded and processed only when block tiles are being build. That happens when new blocks are added to the Block Descriptor List file or block tiles image is missing or corrupt.

## Texture directory
You can set different directory. Every texture, that is listed below the directive, will be loaded by pigmap from the directory specified. To do that, following syntax is used:

`$ /different/path/to/the/textures`

Directory will be active until end of the list, or until another directory directive is encountered. Directory must be relative to the image path (either where pigmap executable is located, or where image path is configured with `-g` parameter).

## Textures
Simple texture is defined by file's fullname (including extension, which should be PNG) on a separate line.

## Directives
Directives are used to apply different filters and processing to the texture. For example, using directives you can colorize leaves textures. Worth mentioning, that filters are applied to the copy of a texture stored in memory by pigmap. So original files are never modified.

To use directive - prefix a line with `/`:

`/ texturename.png %DIRECTIVES%`

**Note:** Directives are applied in order of appearance.

Available directives are listed below.

### RENAME
`RENAME` directive assigns new name to the loaded texture. New name should include original texture's file extension. Renamed texture is only stored in memory during pigmap execution. To use such texture in Block Descriptor List file, new name should be used instead.

> `RENAME newname`

### DARKEN
`DARKEN` directive darkens each color channel of the loaded texture by a specified factor. Factor is a decimal number from 0 to 1. Using this directive, color balance of the texture can be changed.

> `DARKEN Rfactor Gfactor Bfactor`

### OFFSET, OFFSETTILE
`OFFSET` and `OFFSETTILE` directives offset pixels on the texture by a specified amount along X and Y axes. While first leaves space cleared by offset empty, latter tiles the texture (texture is repeated on the other side).

> `OFFSET xOffset yOffset`

> `OFFSETTILE xOffset yOffset`

### CROP
`CROP` directive crops the image texture by a specified amount from each side of the texture. Cropped space is left transparent.

> `CROP top right bottom left`

### FLIPX
`FLIPX` directive mirrors the texture along X axis. 

Directive does not have parameters.

> `FLIPX`

### EXPAND
`EXPAND` directive acts in a similar way to image resizing. It expands texture by a specified amount along X and Y axes. Directive can be used to fix blank border on the textures of cactus and cake.

> `EXPAND xExpand yExpand`

### OVERLAY
`OVERLAY` directive overlays texture with another. Especially useful for combining textures with alpha channel. Overlaying texture does not have to be listed in texture list, but must be present in the same directory as original texture, that is being overlaid.

> `OVERLAY textureToOverlayWith.png`

### CHEST, LCHEST
`CHEST` and `LCHEST` are special directives, used to generated chest block tiles from chest model textures. These directives generate a couple of new textures prefixed by `/`, and suffixed by `_0` through `_2` for `CHEST` and `_0` through `_6` for `LCHEST`. So any required filters should be listed before these directives.

Directives do not have parameters.