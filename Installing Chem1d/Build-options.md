# Build options
Chem1d makes use of cmake to set the compiler and user defined build options.
When running
```shell
chem1d@workstation:~/Codes/chem1d/build$ cmake ..
```
from the *build* the build environment will be configured with the default settings.
However, chem1d has several optional build settings.
These can be enabled or disabled by calling cmake as:
```shell
chem1d@workstation:~/Codes/chem1d/build$ cmake -Dkey=val ..
```
in which, key is the option and val is the value of said option.

As an example, by default our Chemkin to trot converter is not compiled, but can be enabled by calling chem1d as:
```shell
chem1d@workstation:~/Codes/chem1d/build$ cmake -DTOOLS_TROT=TRUE ..
```
After which, the code can be compiled as normal by calling
```shell
chem1d@workstation:~/Codes/chem1d/build$ make install
```

Another useful option is to compile chem1d with debugging enabled.
This is a very useful option which most of us do not use enough, since it often finds nasty bugs for you.
When calling cmake, debugging can be enabled with: (the default value is *RELEASE*)
```shell
chem1d@workstation:~/Codes/chem1d/build$ cmake -DCMAKE_BUILD_OPTIONS=DEBUG ..
```
This disables all kind of compile time optimizations, reducing the compile time significantly faster.
More importantly, it keeps the debugging symbols intact.
As such a segmentation fault will provide you with information about the last executed line of code.
Instead of some kind of hexadecimal memory address which no person on earth can understand.
The debugging mode also enables basic out of bounds checking.
Programming Fortran just became as easy as coding in Matlab or python!
If I (Thijs) has time (a lot of), I will setup Gitlab such that it mandates correct compilation and execution with debugging enabled before an push to master is accepted.
Moreover, I will extend the debugging option to include checking of uninitialized variables, and invalid math operation (e.g., division by zero).

Of course it is also possible to enable several user options at the same time:
For example,
```shell
chem1d@workstation:~/Codes/chem1d/build$ cmake -DCMAKE_BUILD_OPTIONS=DEBUG -DTOOLS_TROT=TRUE ..
```
can be used to enable the build of trot and to enable debugging options.
