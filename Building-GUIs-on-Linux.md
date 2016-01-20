1. Build static GUI binaries for `egs_gui`, `egs_inprz`, and `egs_view`
2. Use `chrpath -d` on each binary to remove `rpath` and `runpath` settings (`readelf -d` to see it)
3. Put binaries inside a directory called `EGSnrc-guis-linux` and zip it.