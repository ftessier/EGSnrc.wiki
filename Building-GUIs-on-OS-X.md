#### Building Qt GUIs

To compile the EGSnrc Qt graphical user interfaces on OS X, follow these steps:

1. Clone a copy of EGSnrc, preferably on a fresh OS X install
2. Configure EGSnrc as usual, using `HEN_HOUSE/scripts/configure` with configuration file name `osx.conf`
3. Install qt with homebrew: `brew install qt`
4. Find out where Qt was installed: `brew info qt | grep Cellar`
5. Define environment variable for the Qt location: `export QTDIR=/path/to/qt/`
6. Go to `$HEN_HOUSE/gui/egs_gui` and issue the `make` command
7. If the build fails with error `'Qt3Support/Q3MimeSourceFactory' file not found`, delete the corresponding `#include` line from all `ui` generated files, and issue `make` again
8. Go to `$HEN_HOUSE/bin/osx/` and issue the command `macdeployqt egs_gui.app` to create a self-contained bundle which comprise the Qt run time libraries
9. Repeat steps 6-8 for GUIs `$HEN_HOUSE/gui/egs_inprz` and `$HEN_HOUSE/egs++/view`
10. Update the library path for the libegspp library: `install_name_tool -change /whatever/is/there/libegspp.dylib libegspp.dylib $HEN_HOUSE/bin/osx/egs_view.app/Contents/MacOS/egs_view`