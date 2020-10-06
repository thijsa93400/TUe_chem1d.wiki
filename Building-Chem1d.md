# Building Chem1d from source
This page describes how to build [Chem1d](Home) from the source files provided in the [GitLab](https://gitlab.tue.nl/van-oijen/chem1d/) repository.
This description is made for Microsoft Windows and for Ubuntu Linux.
For both operating systems [CMake](https://en.wikipedia.org/wiki/CMake) is used in combination with the [GNU Compiler Collection (GCC)](https://en.wikipedia.org/wiki/GNU_Compiler_Collection) to build the source code.

## Microsoft Windows
On Windows systems there are two ways to compile Chem1d from source:
1. In Windows 10 there is support for [Windows Subsystems for Linux (WSL)](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux)
2. For older systems a ported version of GNU tools should be used (a native Windows install).

If you use WSL a virtual machine is installed, in this virtual machine Linux runs like Linux.
When you compile Chem1d inside WSL, you can only run Chem1d inside the virtual machine.
If you use ported Linux tools, this does not have to be the case.
We provide separate instructions for both, in either case you must use a terminal like environment.
For those wo think the the default windows command promt is ugly and cumpersome, recently Microsoft released the [windows terminal](https://www.microsoft.com/en-us/p/windows-terminal/9n0dx20hk701?activetab=pivot:overviewtab).
It is not required, but you can use it.

### Windows Subsystems for Linux
Start by following the instructions from Microsoft [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10), if possible make the update to WSL 2 it should be much improved.
The update to WSL 2 can be a bit challenging, so if you do not feel confident just keep WSL 1.
After installing WSL you can install your favorite Linux distribution directly from the [Microsoft store](https://aka.ms/wslstore), Ubuntu is generally perceived to be the most user-friendly (the one this instruction assume you use).
At this stage you have an app called "Unbuntu", which launches Ubuntu in a terminal.
WSL does not support any form of graphical interface, so you must use the terminal.
The remaining instructions are identical to the instructions of Linux (start where the terminal instruction start).

### Native Windows install
For a native build of Chem1d on Windows we need compilers, for this we will use the GNU compilers.
The GNU compilers are officially developed for Unix like systems, so ports to Windows systems must be used.
This makes compiling Chem1d on Windows a bit more challenging than on Linux, but no worries I will help you.
Because we will need some Linux tools anyway, we are going to use a Linux like cross-compile tool for Windows.
Sounds complicated, but the only important thing you have to know is that you will use a Linux emulator to do the building.
The Linux emulator we are using is called [msys2](https://www.msys2.org/), the installer can be downloaded from [Github](https://github.com/msys2/msys2-installer/releases).
Install msys2, by default it will be installed to _C:\msys64\_ which is fine.

After installing, you can launch your Linux terminal emulator.
In this _C:\msys64_ folder there are three executables (three flavors of emulator): 
1. _msys2.exe_ a Linux emulator if you compile code using this one it can only run in this one.
2. _mingw64.exe_ minimal Linux emulation intended to compile for native 64bit Windows
3. _mingw32.exe_ minimal Linux emulation intended to compile 


### Building chem1d
The first step is to clone the chem1d source to your local machine.
In Github Desktop the keyboard shortcut ***CTRL+SHIFT+O*** this will open the _Clone a repository_ window.
From there you can select from three different option clone from _GitHub.com_, _GitHub Enterprise Server_ or _URL_, we will select the _URL_ option, see image:

![GitLabDesktop_url](uploads/d9857c2480de5a03af5a608068bfbde2/GitLabDesktop_url.PNG)

It then asks you to provide the URL, provide:
>>>
https://gitlab.tue.nl/van-oijen/chem1d.git
>>>
Then chose a path of your choosing where the repository will be cloned to (I chose _D:\Documents\Codes\_).
Click on _clone_, it will then ask for your username and password of <https://gitlab.tue.nl> provide those.
It should now clone the repository to your chosen path.

To build chem1d a terminal is necessary.
In Windows 10 one can open a terminal by opening the Windows start menu, searching for *PowerShell* and pressing enter.

The second step is configuring the building environment. We will do this in the _build_ folder, first _cd_ to this folder:
```powershell
C:\Users\Username> D:
D:\> cd Documents\Codes\chem1d
D:\Documents\Codes\chem1d> mkdir build
D:\Documents\Codes\chem1d> cd build
```
The first command will change the drive letter (I cloned chem1d to my D-drive), the second goes to the chem1d source code, the third makes the build folder, and the last changes the directory to the build folder.
This is done using the following command from the chem1d build directory:
```powershell
D:\Documents\Codes\chem1d\build> cmake -G "Unix Makefiles" ..
```
This step can also be completed with the CMake graphical user interface. To do so open the CMake GUI from the Windows start menu. Locate your build and source directories in the chem1d directory and press _Configure_. After the configure all available options for the build can be seen and turned on or off. If these options are changed the _Configure_ button has to be pressed again. When all options are set as planned press the _Generate_ button. The options can also be set on the command line using the switch _-D <option>=ON_.

Once this is complete the real building can start. This can only be performed from the command line. To do so run
```powershell
D:\Documents\Codes\chem1d\build> make install
```
from the {{{chem1d\build}}} directory.

The chem1d and selected tools binaries are now found in the _bin_ directory. If necessary this _bin_ directory can be placed anywhere and the rest of the source code can be removed.

## Ubuntu Linux
This manual is written with Ubuntu Linux in mind.
All commands can also be used in other Debian based Operating Systems.
For other Linux distributions the installation of requirements must be adapted to your specific distro, but in general the build commands can be used in all distributions.
The build process relies on using the terminal, which can be launched using the keyboard shortcut *CTRL+ALT+T*.

### Installing requirements
These install requirements assume you are not using a cluster, for those using one of the Eindhoven University of Technology compute clusters there is a dedicated section.
In Ubuntu Linux the installation of the chem1d requirements can be performed from the terminal by entering:
```shell
chem1d@workstation:~$ sudo apt-get install build-essential gcc gfortran g++ make cmake git
```

### Building chem1d
The first step is to checkout the chem1d source.
To do so navigate to a location where you wish to clone the source code to.
This can be done by using cd (Change Directory), for example
```shell
chem1d@workstation:~$ cd ~/Codes
```
The *~* means the current users home drive, in Linux this home drive should be used for all user files.
The Chem1d repository can now be cloned to the local machine using:
```shell
chem1d@workstation:~/Codes$ git clone https://gitlab.tue.nl/van-oijen/chem1d.git
```
This command will clone the repository from the GitLab server to your local machine, it will create a new folder called *chem1d*.
The command will also ask for your username and password of the TU/e GitLab server.
If you want to do development work on Chem1d it is advised to read how to use Git, a good tutorial can be found [here](https://www.tutorialspoint.com/git/).
When you just want to use Chem1d, knowing the above *clone* command is sufficient.

The second is to configure the Chem1d build, first we have to make a *build* folder in our Chem1d folder:
```shell
chem1d@workstation:~/Codes$ cd chem1d
chem1d@workstation:~/Codes/chem1d$ mkdir build
chem1d@workstation:~/Codes/chem1d$ cd build
```
Now the building environment can be configured using cmake,
```shell
chem1d@workstation:~/Codes/chem1d/build$ cmake ..
```
Once this is complete the real building can start. This can only be performed from the command line. To do so run
```shell
chem1d@workstation:~/Codes/chem1d/build$ make install
```
This should start compiling the source code, which takes a minute or two.

The chem1d and selected tools binaries are now found in the *bin* directory.
If necessary this *bin* directory can be placed anywhere and the rest of the source code can be removed.

### Building on clusters
This guide assumes you know how to ssh into the compute clusters.
Normally the required modules should alread be loaded, if an error occurs load the modules described blow, these are cluster specific!

If you use [newcluster.wtb.tue.nl](newcluster.wtb.tue.nl) you can load the required modules with:
```shell
[user@masternode ~] module load gcc/6.2.0
```

If you use [hpc.tue.nl](hpc.tue.nl) then the required modules can be loaded using
```shell
[user@tue-login ~] module load gcc/9.2.0 cmake/3.11.4
```
Afterward you can follow the build instructions provided above under the Linux section (the repository can directly be cloned to the cluster).
