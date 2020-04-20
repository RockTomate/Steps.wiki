# Compile DLL

## Brief
Compiles C# scripts into DLL

## Input Fields

### General
#### Output Path (required)
File path to where new DLL will be exported to.

#### Treat Warnings As Errors
If true, any warnings will cause compilation error.

#### Script Paths (required)
Scripts that will be compiled into a DLL.

#### Resources
Paths to resources that will be embedded into DLL.

### Assembly Info
#### Generate
Specify whether or not we want to generate assembly info for this DLL.

NOTE: Keep this option disabled if you plan to include an existing assembly info file, otherwise you'll end up with compilation errors!.

#### Assembly Version
Specify the version the DLL.

[assembly: AssemblyVersion("<major>.<minor>.<revision>")].

#### File Version
Value specifying the Win32 file version number. This normally defaults to the assembly version.

[assembly: AssemblyFileVersion("<major>.<minor>.<revision>")].

#### Description
A short description that summarizes the nature and purpose of the assembly.

[assembly: AssemblyDescription("<description>")].

#### Company
Value specifying a company name.

[assembly: AssemblyCompany("<company>")].

#### Copyright
Value specifying copyright information.

[assembly: AssemblyCopyright("<copyright>")].

#### Trademark
Value specifying trademark information.

[assembly: AssemblyTrademark("<trademark>")].

#### Product
Value specifying product information.

[assembly: AssemblyProduct("<product>")].

### References
#### Additional References
Paths to references.

### Compile Symbols
#### Additional Compile Symbols
*no description provided*

#### Build Target Compile Symbols
Specify from which build target should compile symbols be copied.

### Arguments
#### Include Debug Info
Whether or not debug information should be included in the DLL.

#### Optimize
Whether DLL should be optimized.

#### Unsafe
Whether unsafe code should be allowed.

#### Additional Arguments
Additional compile arguments.


## Output Fields

### General

### 

#### Is Success
Specifies if this Step was executed with no errors.

