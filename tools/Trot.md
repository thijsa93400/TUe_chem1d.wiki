The trot tool is an additional tool that can convert any mechanism in CHEMKIN format to a mechanism file that is suitable for running in CHEM1D. By default, compiling CHEM1D does not create the binary for this tool and has to be enabled using CMAKE.

### Enabling Trot
- From the build folder, run ccmake <dir of src>, turn on trot tools
- Build and compile CHEM1D as before.
- The trot tool will appear in the bin folder along with the chem1d executable.

### Using Trot
- Run trot to generate a sample "task.dat" file.
- List in the 5th, 6th and 7th lines the names including extention; the reaction, thermodynamic, and transport data, in this exact order.
- Running trot now will generate a scheme.dat file which will list errors if any. Debug accordingly and run trot again.
- The error free scheme.dat file can now be used in CHEM1D.

Note: Make sure that the data supplied to trot follows CHEMKIN input file standards
