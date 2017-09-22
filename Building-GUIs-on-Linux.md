To compile dynamically linked EGSnrc Qt graphical user interfaces on Linux:

1. Install the Qt4 development tools (`libqt4-dev` or `libqt4-devel` package in many distributions)
2. Define the `QTDIR` environment variable to point to the location of the Qt4 development directory on your system. For example, on CentOS add the line `export QTDIR=/usr/lib64/qt4` to your ~/.bashrc file and source it (or open a new terminal window). On Ubuntu the location is `export QTDIR=/usr/share/qt4`.
3. Go to `$HEN_HOUSE/egs++/view` and issue the `make` command
4. Go to `$HEN_HOUSE/gui/egs_gui` and issue the `make` command
5. Go to `$HEN_HOUSE/gui/egs_inprz` and issue the `make` command