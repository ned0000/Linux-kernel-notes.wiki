# Processor family
The processor type is x86-64. It's 64-bit kernel.

# Generate tags file for editor
1. Enter kernel directory.

2. Use following command to generate .config file.
```
make menuconfig
```
3. Use following command to generate TAGS file, because I'm using Emacs editor. The size of the generated TAGS file will be about 170MB, so it will take a while for the generation process.
```
make TAGS
```

