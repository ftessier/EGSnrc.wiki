#### Building Qt GUIs

To compile the EGSnrc Qt graphical user interfaces on OS X, follow these steps:

1. Clone a copy of EGSnrc, preferably on a fresh OS X install
2. Configure EGSnrc as usual, using `HEN_HOUSE/scripts/configure` with configuration file name `osx.conf`
3. Install homebrew: `ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
4. Use homebrew to install qt with qt3support: `brew install --with-qt3support qt`
5. Find out the path to the Qt installation directory: `brew info qt | grep ^/.*/qt/`
6. Define a corresponding `QTDIR` environment variable: `export QTDIR=/path/to/qt/`
7. Go to `$HEN_HOUSE/gui/egs_gui` and issue the `make` command
8. Go to `$HEN_HOUSE/bin/osx/` and issue the command `macdeployqt egs_gui.app` to create a portable bundle (with self-contained Qt run time libraries).
9. Repeat steps 6-8 for GUIs `$HEN_HOUSE/gui/egs_inprz`
10. Go to `$HEN_HOUSE/egs++/view` and issue the `make` command
11. It is not possible to bundle egs_view, so extract the executable from the `$HEN_HOUSE/bin/osx/egs_view.app/Contents/MacOS` directory.
12. Update the egs_view library path for the libegspp library: `install_name_tool -change /whatever/path/libegspp.dylib libegspp.dylib egs_view`
13. Put `egs_gui.app`, `egs_inprz.app` and `egs_view` inside a directory `EGSnrc-guis-osx` and zip it