# Building Chem1d from source
This page describes how to build [Chem1d](Home) from the source files provided in the [GitLab](https://gitlab.tue.nl/van-oijen/chem1d/) repository.
This description is made for Microsoft Windows and Ubuntu Linux.
For both operating systems [CMake](https://en.wikipedia.org/wiki/CMake) is used in combination with the [GNU Compiler Collection (GCC)](https://en.wikipedia.org/wiki/GNU_Compiler_Collection) to build the source code.

## Microsoft Windows
On Windows systems there are two ways to compile Chem1d from source:
1. In Windows 10 there is support for [Windows Subsystems for Linux (WSL)](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux)
2. For older systems a ported version of GNU tools should be used (a native Windows install).

If you use WSL a virtual machine is installed, in this virtual machine, Linux runs like Linux.
When you compile Chem1d inside WSL, you can only run Chem1d inside the virtual machine.
If you use ported Linux tools, this does not have to be the case.
We provide separate instructions for both.
In either case, you must use a terminal-like environment.
For those who think the default windows command prompt is ugly and cumbersome, recently Microsoft released the [windows terminal](https://www.microsoft.com/en-us/p/windows-terminal/9n0dx20hk701?activetab=pivot:overviewtab).
It is not required, but you can use it.

### Windows Subsystems for Linux
Start by following the instructions from Microsoft [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10), if possible make the update to WSL 2 it should be much improved.
The update to WSL 2 can be a bit challenging, so if you do not feel confident just keep WSL 1.
After installing WSL you can install your favorite Linux distribution directly from the [Microsoft store](https://aka.ms/wslstore), Ubuntu is generally perceived to be the most user-friendly (the one this instruction assume you use).
At this stage, you have an app called "Unbuntu", which launches Ubuntu in a terminal.
WSL does not support any form of a graphical interface, so you must use the terminal.
The remaining instructions are identical to the instructions of Linux (start where the terminal instruction start).

### Native Windows install
For a native build of Chem1d on Windows, we need compilers.
For this, we will use the GNU compilers.
The GNU compilers are officially developed for Unix-like systems, so ports to Windows systems must be used.
This makes compiling Chem1d on Windows a bit more challenging than on Linux, but no worries I will help you.
Because we will need some Linux tools anyway, we are going to use a Linux like cross-compile tool for Windows.
Sounds complicated, but the only important thing you have to know is that you will use a Linux emulator to do the building.
The Linux emulator we are using is called [msys2](https://www.msys2.org/), the installer can be downloaded from [Github](https://github.com/msys2/msys2-installer/releases).
Install msys2, by default it will be installed to _C:\msys64\_ which is fine.

After installing, you can launch your Linux terminal emulator.
In this _C:\msys64_ folder there are three executables (three flavors of the emulator): 
1. _msys2.exe_ a Linux emulator if you compile code using this one it can only run in this one.
2. _mingw64.exe_ minimal Linux emulation intended to compile for native 64bit Windows.
3. _mingw32.exe_ minimal Linux emulation intended to compile for native 32bit Windows.
If you feel fancy you can add all of these to the Windows terminal, see instruction provided [here](https://www.msys2.org/docs/terminals/).

The last two options allow you to compile chem1d and use it anywhere on your computer.
However, it is advised is to only install packages from _msys2.exe_.
First, we are going to update all packages and install some extra ones, so launch _C:\msys64\msys2.exe_.
After launching, you will be prompted with a nice black terminal, run:
```shell
chem1d@workstation:~$ pacman -Syuu
```
As of writing this, the main repository of packages is currently down, which makes the update painfully slow.
I have added a section on how to disable the main repository, such that it will immediately jump to the secondary (instead of waiting for the time-out).
After running the command it might ask to restart the terminal, do this.
When the terminal is back rerun the _pacman -Syuu_ command until it tells you that all packages are up to date.

Now it is time to install compilers and other stuff!
For the remainder, we will assume you wish to build chem1d, such that you can use it outside msys2.
Furthermore, we will assume you are running a 64bit operating system (32 bit systems are practically gone).
To install the required packages run (from _msys2.exe_!):
```shell
chem1d@workstation:~$ pacman -Sy mingw-w64-x86_64-toolchain  mingw-w64-x86_64-cmake git vim
```
This should have installed all packages we are going to need.
Now close _msys2.exe_ and open _mingw64.exe_ (remember, native compiling for 64bit machine).

We are now ready to get a copy of chem1d and compile are the code.
In this example, I am going to store and compile the code in _D:\Documents\Codes\chem1d_.
First, we have to change the directory:
```shell
chem1d@workstation:~$ cd /d/Documents/Codes/
```
Next, we can clone the Chem1d repository:
```shell
chem1d@workstation:/d/Documents/Codes/$ git clone https://gitlab.tue.nl/van-oijen/chem1d.git
```
It should ask for the username and password you provided at <https://gitlab.tue.nl>, provide those.
Congratulations, you have obtained a copied the chem1d GitLab repository to your machines.
You know, this provided two-way traffic, improvements you make can be send back.

The final step compiling, with the _mingw64.exe_ terminal open, create a new directory:
```shell
chem1d@workstation:/d/Documents/Codes/$ mkdir chem1d/build
```
Change into the build directory
```shell
chem1d@workstation:/d/Documents/Codes/$ cd chem1d/build
```
Now, generate the make files
```shell
chem1d@workstation:/d/Documents/Codes/chem1d/build$ cmake -G "Unix Makefiles" ..
```
Finally, time to compile!
Run the command:
```shell
chem1d@workstation:/d/Documents/Codes/chem1d/build$ make install
```
This should create the chem1d inside the _D:\Documents\Codes\chem1d\bin_ folder.
You can test if it works by running one of the test cases.
The version you compiled should also be able to run from cmd.exe or in matlab with:
```matlab 
>> system('D:\Documents\Codes\chem1d\bin\chem1d.exe')
```

### Disable msys repositories
The main repository of msys2 tends to be down.
You can disable it in a simple text-file, pacman will then resort directly to the secondary repository which makes updating much faster.
If you installed msys2 on its default location, navigate in the windows explorer to:
>>>
 C:\msys64\etc\pacman.d
>>>
In this folder there should be three _mirrorlist.x_ files, you have to open each of these using notepad.
The file should contain a list of _server = http:/xxxx_, you can disable any of these by commenting the line with a _#_ symbol.
The first line is the default server, in _mirrorlist.mingw32_ this line reads:
>>>
 Server = http://repo.msys2.org/mingw/i686/
>>>
Modify it to
>>>
 #Server = http://repo.msys2.org/mingw/i686/
>>>
Do this also in _mirrorlist.mingw64_ and _mirrorlist.msys_ (the i686 part will be different in each of these).

## Ubuntu Linux
This manual is written with Ubuntu Linux in mind.
All commands can also be used in other Debian based Operating Systems.
For other Linux distributions the installation of requirements must be adapted to your specific distro.
But in general, the build commands can be used in all distributions.
The build process relies on using the terminal, which can be launched using the keyboard shortcut *CTRL+ALT+T*.

### Installing requirements
These install requirements assume you are not using a cluster, for those using one of the Eindhoven University of Technology compute clusters there is a dedicated section.
In Ubuntu Linux the installation of the chem1d requirements can be performed from the terminal by entering:
```shell
chem1d@workstation:~$ sudo apt-get install build-essential gcc gfortran g++ make cmake git
```

### Building chem1d
The first step is to clone the chem1d reposository.
To do so navigate to a location where you wish to clone the source code.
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

First, we have to make a *build* folder in our Chem1d folder:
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
Normally the required modules should already be loaded, if an error occurs load the modules described below, these are cluster-specific!

If you use [newcluster.wtb.tue.nl](newcluster.wtb.tue.nl) you can load the required modules with:
```shell
[user@masternode ~] module load gcc/6.2.0
```

If you use [hpc.tue.nl](hpc.tue.nl) then the required modules can be loaded using
```shell
[user@tue-login ~] module load gcc/9.2.0 cmake/3.11.4
```
Afterward, you can follow the build instructions provided above under the Linux section (the repository can directly be cloned to the cluster).
