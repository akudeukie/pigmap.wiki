File _blocktextures.list_ is used to list textures, that are required for pigmap to build block tiles. It also complements Block descriptor list file.

File is processed sequentially, line by line. Where each line is either a comment ( **#** ), a directory directive, texture or directive.

# Texture directory
You can set different directory. Every texture, that is listed below the directive, will be loaded by pigmap from the directory specified. To do that, following syntax is used:
> $ /different/path/to/the/textures

Directory will be active until end of the list, or until another directory directive is encountered. Directory must be relative to the image path (either where pigmap executable is located, or where image path is configured with -g parameter).

# Textures

# Directives