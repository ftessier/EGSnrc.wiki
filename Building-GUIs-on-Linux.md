To compile standalone versions of EGSnrc Qt graphical user interfaces on Linux for a release:

1. Build static GUI binaries for `egs_gui`, `egs_inprz`, and `egs_view`
2. Use `readelf -d` to check the values of `rpath` and `runpath`
2. Use `chrpath -d` on each binary to delete `rpath` and `runpath` values
3. Put binaries inside a directory called `EGSnrc-guis-linux` and zip it