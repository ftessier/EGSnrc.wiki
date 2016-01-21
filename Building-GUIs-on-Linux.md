To compile standalone versions of EGSnrc Qt graphical user interfaces on Linux for a release:

1. Go to `$HEN_HOUSE/pieces/linux` and set variable `qt4` in the Makefile to point to a static Qt4 build
2. Build static GUI binaries for `egs_gui`, `egs_inprz`, and `egs_view` by issuing `make` (also builds `egs_configuration`)
3. Use `readelf -d` to check the values of `rpath` and `runpath`
4. Use `chrpath -d` on each binary to delete `rpath` and `runpath` values
5. Put binaries inside a directory called `EGSnrc-guis-linux` and zip it