## 1. Install prerequisite software

Before installing EGSnrc on Linux, ensure the following software is installed. Fortran, C and C++ Compilers are not installed on OS X by default. These instructions are valid for a pristine copy of OS X El Capitan. If you already have development tools installed, such as Xcode for example, you may have to adjust the installation procedure to prevent interfering your existing software build chain.

1. a Fortran compiler (preferably `gfortran`)
2. a C compiler (preferably `gcc`)
3. a C++ compiler (preferably `g++`)
4. the GNU `make` utility
5. the Tcl/Tk interpreter and widget toolkit
6. the Grace plotting tool


#### Compilers and GNU make utility

You may use any working Fortran, C and C++ compilers on your system. We develop and use EGSnrc with the GNU compilers `gfortran`, `gcc` and `g++`, so these are recommended. If you use other compilers, you may have to adjust compilation options in the configuration stage in order for EGSnrc to work as expected with your compilers. EGSnrc also relies on a `make` tool, which controls and automates the software building process: most EGSnrc applications are built by issuing the `make` command in the appropriate directory. There are various implementations of `make`, but EGSnrc relies on features of the GNU implementation.

Open the Terminal application in OS X and issue the following command to install `gcc`, `g++`, and the GNU `make` utlity:
```
xcode-select --install
```

The GNU Fortran compiler `gfortran` is not available within OS X, hence you need to download `gfortran-5.2-bin.tar.gz` from [http://hpc.sourceforge.net/](http://hpc.sourceforge.net/). Then open the Terminal application, go to the directory where you downloaded the file and extract the files to `/usr/local/`:
```bash
cd /path/to/download/directory/
sudo tar -xzvf gfortran-5.2-bin.tar.gz -C /.
```

To check that you have working Fortran, C, C++ compilers and the GNU `make` tool, issue the following commands (or equivalent ones if you are using other compilers) inside the Terminal application:
```bash
gfortran --version          # should report your Fortran compiler version       
gcc --version               # should report your C compiler version
g++ --version               # should report your C++ compiler version
make --version              # should report "GNU Make" on first line
```

#### Tcl/Tk

Tcl/Tk is installed by default on OS X El Capitan, which you can check with the following command in the Terminal application:
```bash
echo 'puts [info patchlevel]; exit 0' | wish        # (optional) should report version 8.0 or newer
'''

#### Grace

The easiest way to get the Grace plotting tool on OS X is to install QtGrace, which is a port of the original Grace software to the Qt toolkit and which can run under Linux, OS X and Windows. You can download QtGrace from http://sourceforge.net/projects/qtgrace/.


## 2. Download EGSnrc

To use the EGSnrc toolkit you must copy the entire EGSnrc directory tree to your computer. All the project files are grouped in a single top-level `EGSnrc` directory which you can put just about anywhere on your system (preferably under your home directory for a single-user installation). We recommend that you use `git` to clone the EGSnrc repository, but alternatively you may download a compressed image of the EGSnrc directory.

##### Clone the git repository (preferred method)

1. Open a terminal shell
2. Check that git is available on your system: `git --version`
3. Change directory to the desired install location: `cd path/to/your/install/location`
4. Clone the EGSnrc repository: `git clone git@github.com:nrc-cnrc/EGSnrc.git`

##### Download as a zipped archive (alternative method)

1. Download the compressed image [EGSnrc-master.zip](https://github.com/nrc-cnrc/EGSnrc/archive/master.zip)
2. Move the `EGSnrc-master.zip` file to the desired install location
3. Uncompress the archive using the `unzip` command-line tool, or your favorite utility
4. If you want, you can rename the inflated `EGSnrc-master` directory to `EGSnrc` 


## 3. Configure EGSnrc

Once you have the EGSnrc source code on your computer, you must configure EGSnrc for your particular operating system and software environment, using either a configuration GUI or a configuration shell script that prompts you for configuration options on the command-line.

##### Configure using the shell script (most flexible method)

1. Open a terminal bash shell
3. For a fresh install, clear existing EGSnrc environment variables: `export HEN_HOUSE= EGS_HOME= EGS_CONFIG=`
2. Go to your EGSnrc directory: `cd path/to/EGSnrc/directory`
4. Launch the configuration script: `./HEN_HOUSE/scripts/configure`
5. Answer prompts and follow instructions rigorously