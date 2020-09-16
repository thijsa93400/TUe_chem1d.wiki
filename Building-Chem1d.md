= Building chem1d from source =

[[TOC(heading=Chem1dGuide, depth=1, Chem1dGuide, Chem1d, Chem1dInstallManual, Chem1dBuild, Chem1dCygwinPackageList, Chem1dUserManual, Chem1dReferenceManual, DeveloperWorkFlow, DeveloperSubversion, DeveloperBuildBot, DeveloperEclipse, DeveloperVisualStudio, Chem1dFaq)]]

This page describes how to build [wiki:Chem1d Chem1d] from the source files provided in the [https://tfe-ct-svn.wtb.tue.nl/browser Subversion repository]. This description is made for Microsoft Windows and for Ubuntu Linux. For both operating systems starting from revision [149] CMake is used in combination with the GNU Compiler Collection (GCC). Older revision use the GNU toolchain and their build process is described in [wiki:Chem1dBuildOld Chem1dBuildOld].

[[TOC(inline, heading=Building chem1d from source)]]

== Microsoft Windows ==

To build [wiki:Chem1d Chem1d] from source on Microsoft Windows several tools are needed that are not included in Windows. These tools have to be installed before [wiki:Chem1d Chem1d] can be build from the source files.

=== Installing requirements ===

To be able to install chem1d first the toolchain for a FORTRAN build has to be set up. The first step in the toolchain is [wiki:DeveloperSubversion DeveloperSubversion]. The recommended SVN provider is SlikSVN and it can be downloaded from [http://www.sliksvn.com/en/download sliksvn.com]. To have a graphical interface with SVN integrated into Windows Explorer one could also use [http://tortoisesvn.net/downloads.html TortoiseSVN]. Slik SVN is required for full functionality, but TortoiseSVN is recommended as an addition for most Windows users. For both SVN packages the typical installation is good enough for our purposes. Of course advanced users are encouraged to determine their own installation requirements.

The second requirement in the toolchain is [http://cmake.org CMake]. To be able to build [wiki:Chem1d Chem1d] download the latest version of CMake from the [http://cmake.org/cmake/resources/software.html downloads section] and install it. The compilers to be used are found in the GNU Compiler Collection. These can be downloaded in binary form from [http://www.equation.com/servlet/equation.cmd?fa=fortran equation.com]. Please install these compilers and the included version of GNU make. The last piece of software needed to build [wiki:Chem1d Chem1d] is the Microsoft Windows Software Development Kit (SDK). Please downloaded from [http://msdn.microsoft.com/en-us/windows/bb980924 Microsoft] and install.

To get everything functioning properly the Path environmental variable has to be adapted. To do so open the Windows menu and right-click on {{{Computer}}}. Now select {{{Properties}}} and click on {{{Advanced system settings}}} and in this screen click on {{{Environmental Variables...}}}. In the bottom section select the {{{Path}}} variable and click {{{Edit}}}. Now add {{{;C:\Program Files\Microsoft SDKs\Windows\v7.1\Bin;C:\Program Files\CMake 2.8\bin}}} at the end of the line and click {{{OK}}} three times.

||[[Image(https://tfe-ct-svn.wtb.tue.nl/raw-attachment/wiki/Chem1dBuild/path1.png)]] ||[[Image(https://tfe-ct-svn.wtb.tue.nl/raw-attachment/wiki/Chem1dBuild/path2.png)]]||

=== Building chem1d ===

To build chem1d a terminal is necessary. In Windows XP one can open a terminal by opening the Windows start menu, clicking {{{Run...}}}, entering {{{cmd}}} and clicking {{{OK}}}. In Windows Vista or Windows 7 the terminal is opened by opening the Windows menu and entering {{{cmd}}} into the search field and pressing {{{Enter}}}.

The first step is to checkout the chem1d source. To do so navigate to a suitable location, using {{{cd}}}. The complete path of this location cannot be too long due to constraints in the line width of the FORTRAN source files. At this location enter:

{{{
    #!sh
    svn co https://tfe-ct-svn.wtb.tue.nl/svn/chem1d/<source-path> <dest-path>
}}}

where {{{<source-path>}}} is the path of the copy you need and {{{<dest-path>}}} is the location where your working copy should be downloaded. For the latest development version use {{{trunk}}} as the path. Other paths, including stable releases and experimental branches, can be looked up in the [https://tfe-ct-svn.wtb.tue.nl/browser source browser]. Then navigate to the {{{<dest-path>}}} directory. This step can also be performed using a Graphical User Interface (GUI) with TortoiseSVN from Windows Explorer.

The second step is configuring the building environment. This is done using the following command from the chem1d\build directory:

{{{
    #!sh
    cmake -G "Unix Makefiles" ..
}}}

This step can also be completed with the CMake graphical user interface. To do so open the CMake GUI from the Windows start menu. Locate your build and source directories in the chem1d directory and press {{{Configure}}}. After the configure all available options for the build can be seen and turned on or off. If these options are changed the {{{Configure}}} button has to be pressed again. When all options are set as planned press the {{{Generate}}} button. The options can also be set on the command line using the switch {{{-D <option>=ON}}}.

Once this is complete the real building can start. This can only be performed from the command line. To do so run

{{{
    #!sh
    make install
}}}

from the {{{chem1d\build}}} directory.

The chem1d and selected tools binaries are now found in the {{{bin}}} directory. If necessary this {{{bin}}} directory can be placed anywhere and the rest of the source code can be removed.

||[[Image(https://tfe-ct-svn.wtb.tue.nl/raw-attachment/wiki/Chem1dBuild/cmake-gui1.png)]] ||[[Image(https://tfe-ct-svn.wtb.tue.nl/raw-attachment/wiki/Chem1dBuild/cmake-gui2.png)]]||
||[[Image(https://tfe-ct-svn.wtb.tue.nl/raw-attachment/wiki/Chem1dBuild/cmake-gui3.png)]] || ||

== Ubuntu Linux ==

This manual is written with Ubuntu Linux in mind. All commands can also be used in other Debian based Operating Systems. For other Linux distributions the installation of requirements must be adapted to your specific distro, but in general the build commands can be used in all distributions. Take care to install all packages listed in [wiki:Chem1dLinuxPackageList Chem1dLinuxPackageList] with the proper versions. It is assumed that the reader knows how to use a command line interface.

=== Installing requirements ===

In Ubuntu Linux the installation of the chem1d requirements can be performed from the commandline by entering:

{{{
    #!sh
    sudo apt-get install build-essential gcc gfortran g++ subversion make cmake cmake-gui
}}}

=== Building chem1d ===

The first step is to checkout the chem1d source. To do so navigate to a suitable location, using {{{cd}}}. The complete path of this location cannot be too long due to constraints in the line width of the FORTRAN source files. At this location enter:

{{{
    #!sh
    svn co https://tfe-ct-svn.wtb.tue.nl/svn/chem1d/<source-path> <dest-path>
}}}

where {{{<source-path>}}} is the path of the copy you need and {{{<dest-path>}}} is the location where your working copy should be downloaded. For the latest development version use {{{trunk}}} as the path. Other paths, including stable releases and experimental branches, can be looked up in the [https://tfe-ct-svn.wtb.tue.nl/browser source browser]. Then navigate to the {{{<dest-path>}}} directory.

The second step is configuring the building environment. This is done using the following command from the chem1d\build directory:

{{{
    #!sh
    cmake ..
}}}

This step can also be completed with the CMake graphical user interface. To do so open the CMake GUI (cmake-gui command). Locate your build and source directories in the chem1d directory and press {{{Configure}}}. After the configure all available options for the build can be seen and turned on or off. If these options are changed the {{{Configure}}} button has to be pressed again. The options can also be set on the command line using the switch {{{-D <option>=ON}}}.

Once this is complete the real building can start. This can only be performed from the command line. To do so run

{{{
    #!sh
    make install
}}}

from the {{{chem1d/build}}} directory

The chem1d and selected tools binaries are now found in the {{{bin}}} directory. If necessary this {{{bin}}} directory can be placed anywhere and the rest of the source code can be removed.
