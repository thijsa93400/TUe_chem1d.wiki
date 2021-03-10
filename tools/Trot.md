The trot tool is an additional tool that can convert any mechanism in CHEMKIN format to a mechanism file that is suitable for running in CHEM1D. By default, compiling CHEM1D does not create the binary for this tool and has to be enabled using CMAKE.

## Enabling Trot
The instruction for how to compile trot can be read in the [Build-options](/Installing Chem1d/Build-options)  sections.

### Using Trot
- Run trot to generate a sample "task.dat" file.
- List in the 5th, 6th and 7th lines the names including extention; the reaction, thermodynamic, and transport data, in this exact order.
- Running trot now will generate a scheme.dat file which will list errors if any. Debug accordingly and run trot again.
- The error free scheme.dat file can now be used in CHEM1D.

Note: Make sure that the data supplied to trot follows CHEMKIN input file standards
