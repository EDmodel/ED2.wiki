
# Compiler instruction file

These files are located in directory <code>ED2/ED/build/make</code>.  In case you are part of a group that already uses ED2, the correct configuration file may be already included in the ED2 distribution:
* <i>include.mk.bnl</i>.  Brookhaven National Labs.
* <i>include.mk.bu_geo</i>. Boston University.
* <i>include.mk.cannon</i>.  Harvard's Cannon cluster (formerly known as Odyssey).
* <i>include.mk.sdumont</i>. Santos Dumont Cluster (LNCC).
* <i>include.mk.ugent</i>.  Ghent University.

Otherwise, copy <code>include.mk.gfortran</code> or <code>include.mk.intel</code> to a unique file (e.g. <code>include.mk.mylab</code>).  Below is a list of variables that <b>must</b> be set.  You can add other variables for convenience (for example, create variables that define paths to HDF5 and other libraries). 

| Name               | Description                                                               |
| -------------------|---------------------------------------------------------------------------|
|```MAKE```          | The location of the <code>make</code> command.  This is system-dependent, but typically it is set to ```/usr/bin/make```.  Consider changing this only if you get messages on <code>make</code> command not being found. |
|```BASE```          | The base path where ED2 compiling instructions are located.  The default value ```$(ED_ROOT)/build``` should work for virtually all cases. |
| ```HDF5_INCS```    | The path where the HDF5 include files are located.  If the include files are located in a standard directory (e.g., <code>/usr/include</code>), it is fine to leave this variable empty (i.e., ```HDF5_INCS=```). |
| ```HDF5_LIBS```    | The path where to find HDF5 libraries and dependencies.  A few examples: <ul><li> All libraries (zlib and HDF5) are located in standard directories (i.e., <code>/usr/lib</code>).  this variable should be set as: <br>```HDF5_LIBS= -lz -lm -lhdf5 -lhdf5_fortran -lhdf5_hl```</li><li> HDF5 libraries are located in a non-standard directories (for example <code>/home/ajlotka/Modules/hdf5/1.10.2_intel</code>), but zlib is installed in a standard directory: <br>```HDF5_LIBS= -lz -lm -L/home/ajlotka/Modules/hdf5/1.10.2_intel/lib -lhdf5 -lhdf5_fortran -lhdf5_hl```</li><li> Both zlib and HDF5 libraries are located in a non-standard directories. For example zlib is installed in <code>/home/ajlotka/Modules/zlib/1.2.11_intel</code>  and HDF5 is installed in <code>/home/ajlotka/Modules/hdf5/1.10.2_intel</code>), but zlib is installed in a standard directory: <br><code>ZLIB_HOME=/home/ajlotka/Modules/zlib/1.2.11_intel</code><br><code>HDF5_HOME=/home/ajlotka/Modules/hdf5/1.10.2_intel</code><br><code>HDF5_LIBS= -lm -L$(ZLIB_HOME)/lib -lz -L$(HDF5_HOME)/lib -lhdf5 -lhdf5_fortran -lhdf5_hl</code></li></ul> |
|```USE_COLLECTIVE_MPIO``` | If you have a version of HDF5 compiled in parallel, and you are planning to use parallel runs (i.e., a gridded, multi-polygon simulation, or a coupled ED2-BRAMS simulation), then you may benefit from collective I/O.  In this case, you may set this variable to 1. For single-site runs, or in case your HDF5 file is not compiled with parallel, you can set this variable to 0. |
|```CMACH``` | This informs the compiler of which system you are using.  Possible options include: <ul><li><code>CMACH=PC_LINUX1</code>.  Option for most Linux systems.</li><li><code>CMACH=PC_GFORTRAN</code>. Alternative to above in case you are using gfortran and the option above doesn't work (typically when compiling file [rsys.F90](https://github.com/EDmodel/ED2/blob/master/ED/src/utils/rsys.F90) or [utils_c.c](https://github.com/EDmodel/ED2/blob/master/ED/src/utils/utils_c.c)).</li><li><code>CMACH=MAC_OS_X</code>.  In case you are using Mac OS and compiling with gfortran.  Previous users indicated issues compiling ED2 on Mac systems, so you may need additional changes.</li></ul><p><b>Note</b>. It is unlikely, but depending on the system and compiler options, you may need to edit  [rsys.F90](https://github.com/EDmodel/ED2/blob/master/ED/src/utils/rsys.F90) and [utils_c.c](https://github.com/EDmodel/ED2/blob/master/ED/src/utils/utils_c.c) and provide new, system-specific, settings.</p>|
|```FC_TYPE``` | The type of Fortran/C compilers being used.  Options are: <ul><li>```INTEL```, if using ifort and icc compilers</li><li>```GNU```, if using gfortran and gcc compilers</li><li>```PGI```, if using pgf90 and pgcc compilers</li></ul><p><b>Note</b>. In case you are using mpi compilers (mpif90 and mpicc), you must set ```FC_TYPE``` consistently to the compiler type used to build mpif90 and mpicc.  In case you do not know, you can search for the location of mpif90 in your system (for example, in Linux or Mac you can use command <code>which mpif90</code>), then open the file in any text editor (mpif90 is a script) and look for variable <code>F90BASE</code>.</p>|
|```F_COMP```| The Fortran compiler.  Typical options are: <ul><li>```ifort```, if using Intel Fortran compilers without MPI capabilities.</li><li>```gfortran```, if using GNU Fortran compilers without MPI capabilities.</li><li>```pgf90```, if using PGI Fortran compilers without MPI capabilities.</li><li>```mpif90```, if using MPI capabilities, regardless of the Fortran compiler.</li></ul>|
|```C_COMP```| The C compiler.  Typical options are: <ul><li>```icc```, if using Intel C compilers without MPI capabilities.</li><li>```gcc```, if using GNU C compilers without MPI capabilities.</li><li>```pgcc```, if using PGI C compilers without MPI capabilities.</li><li>```mpicc```, if using MPI capabilities, regardless of the C compiler.</li></ul><p><b>Note</b>.Do not mix different families of Fortran and C compilers. For example, if ```F_COMP=ifort```, then ensure that ```C_COMP=icc```, otherwise the code may have unexpected behaviour.</p>|
|```LOADER```| The Fortran compiler used to generate the executable.  Unless otherwise instructed by system administrators, this variable should be set with the same value as ```F_COMP```.|
|```MOD_EXT```| The extension of module files compiled with Fortran.  Unless otherwise instructed by system administrators, use the default option (```MOD_EXT=mod```).|
|```KIND_COMP``` | This sets compiler flags in case your include.mk file is derived from include.mk.gfortran or include.mk.intel. <ul><li><b>Intel-based options.</b><ul><li>```A```. Full debugging options.  This is <b>strongly</b> recommended whenever you change the source code.  This option will check for uninitialised variables, matrix bound checks, mismatches in argument types between subroutine/function declaration and calls, floating point exceptions, and unused variables and functions.  You will need to compile the code two times.  If using the script <code>install.sh</code>, use option <code>-s 1</code> for the first compilation, <code>-s 2</code> for preparing the second compilation, and <code>-s 3</code> for the second compilation.</li><li>```E```.  Use this option for research simulations.  This option will skip all the checks and use the highest possible optimisation level for maximum simulation speed.</ul></li><li><b>GNU-based options.</b><ul><li>```A```. Full debugging options.  This is <b>strongly</b> recommended whenever you change the source code.  This option will check for uninitialised variables, matrix bound checks, floating point exceptions, and unused variables and functions.</li><li>```E```.  Use this option for research simulations.  This option will skip all the checks and use the highest possible optimisation level for maximum simulation speed.</ul></li></ul><p><b>Note</b>.  Options ```B```, ```C```, and ```D``` are currently deprecated.  They were formerly used to provide intermediate levels of debugging.</p>|
|```F_OPTS```| The list of compilation options for Fortran.  Check the sections on Fortran compilation flags for [ifort](#ifort-flags) and [gfortran](#gfortran-flags) for suggestions. <br><b>Note>/br>If using include.mk based on include.mk.gfortran or include.mk.intel, we recommend keeping the default options and set the type of compilation through ```KIND_COMP```.|
|```C_OPTS```| The list of compilation options for C.<br><b>Note>/br>If using include.mk based on include.mk.gfortran or include.mk.intel, we recommend keeping the default options and set the type of compilation through ```KIND_COMP```.|
|```LOADER_OPTS```| The list of compilation options for the step that generates the executable file.  This is almost always the same options as ```F_OPTS```, except that ```LOADER_OPTS``` rarely has the ```-static``` option.<br><b>Note>/br>If using include.mk based on include.mk.gfortran or include.mk.intel, we recommend keeping the default options and set the type of compilation through ```KIND_COMP```.|
|```F_LOWO_OPTS```| Optional variable, that allows compiling a few Fortran subroutines with slightly lower optimisation level.  This is useful when compiling the code with ifort.<br><b>Note>/br>If using include.mk based on include.mk.gfortran or include.mk.intel, we recommend keeping the default options and set the type of compilation through ```KIND_COMP```.|
|```PAR_DEFS```|This flag defines whether or not the code will be compiled with MPI support.  In case you want MPI support, set ```PAR_DEFS=-DRAMS_MPI```, otherwise, leave it blank (```PAR_DEFS=```).<br><b>Note</b>. In case you want MPI support, you should also set the Fortran and C compilers to mpif90 and mpicc, respectively.  Check variables ```F_COMP```, ```C_COMP```, and ```LOADER_COMP```.|
|```ARCHIVE```|Command to create the ED2 library.  Unless otherwise instructed by system administrators, this variable should be set to<br> ```ARCHIVE=ar rs```.|

# <a name="ifort-flags"></a> Useful Fortran compilation flags for Intel (ifort).

This provides a short summary of compilation options.  Most of the descriptions were taken directly from the Intel compiler manual.  For additional information, type ```man ifort``` in the computer you plan to run ED2. 

## Required/strongly recommended flags for all compilations

| Flag                               | Description                                     |
|------------------------------------|-------------------------------------------------|
|-assume byterecl | Specifies  that the units for the OPEN statement RECL specifier (record length) value are in bytes for  unformatted data files, not longwords (four-byte units). This is the case in ED2. |
|-FR              | Specifies source files are in free format (as opposed to F77 format). All code in ED2 uses free format.     |
|-qopenmp         | Generates  multithreaded code based on OpenMP directives.  This is very useful to speed up simulations as it allows patches to be solved in parallel.  In some ifort systems, the option may be ``-openmp`` instead of ``-qopenmp``. |
|-recursive       | Ensures that subroutines can call themselves recursively (ED2 contains a few recursive subroutines).
|-static          | This prevents linking with shared libraries.  Use this in ```F_OPTS``` only (the ED2 library compilation), not ```LOADER_OPTS``` (the ED2 executable compilation).  |
|-traceback       | Displays the source file traceback information (e.g., line numbers and the tree of calls) at run time when a severe error occurs. |

## Debugging flags (KIND_COMP=A)

| Flag                               | Description                                     |
|------------------------------------|-------------------------------------------------|
|-check all,noarg_temp_created | Enables all check options, with the exception of whether arguments were copied to temporary storage.  This option will check the following:<ul><li><i>Bounds</i>. Checks on  whether  array  sub-script and substring references are within declared bounds. </li><li><I>Format</i>. This will ensure data formatted for output is consistent with variable type, and if output variable is too large to fit in the designated format description field.</li><li><I>Uninitialised variables</i>. Checks that the code does not attempt to use variables that have not been initialized (i.e., assigned a valid initial value).  Also, see ```-ftrapuv```</li></ul>|
|-debug extended.        | This will produce enhanced debug information useful for breakpoints and stepping, and information useful in finding scalar local variables. |
| -debug-parameters all  | Generates debug information for all parameters defined in the program. |
|-fpe0                   | This will issue errors whenever a floating point exception occurs.  This includes: invalid values, division by zero, overflow, and underflow (the latter only if ```-no-ftz``` is set). |
|-fp-stack-check         | Generates extra code after every function call to ensure that the floating-point variables are all in the expected state. In some systems, the option is ```-fpstkchk``` |
|-ftrapuv                | This assigns non-sensical initial values to all local variables, which helps identifying variables that were not properly initialised. |
|-g                      | Produces symbolic  debug information in the object file.  Useful when running a debugger with the model (```idb```, ```gdb```, ```TotalView```, ```ddd```) |
|-gen-interface          | Tells  the  compiler to generate an interface block for each routine (that is, for each SUBROUTINE  and FUNCTION statement) defined in the source file, even if they are not inside modules. |
|-implicitnone           | Sets the default type of a variable to undefined (IMPLICIT NONE). |
|-O0                     | Disables all optimisations.  Debugger works much better when the code optimisation is disabled |
|-no-ftz                 | Prevents the code to flush very small values to zero.  This can be useful to spot incorrectly set variables. |
|-warn declarations      | Enables warnings about any undeclared names.  The compiler will use the default implicit data typing rules for such undeclared names. The IMPLICIT and IMPLICIT NONE statements override this option.|
|-warn errors            | Tells the compiler to change all warning-level messages to error-level messages; this includes warnings about Fortran standards violations.|
|-warn interfaces        | Tells the compiler to check the interfaces of all subroutines called and functions invoked in your compilation against a set of interface blocks stored separately from the source being compiled. |
|-warn uncalled          | Enables warnings when  a  statement  function  is never called. |
|-warn unused            | Enables warnings about variables that are declared but never used. |
|-warn usage             | Enables warnings about questionable programming practices. |

## Performance flags (KIND_COMP=E)

| Flag                               | Description                                     |
|------------------------------------|-------------------------------------------------|
|-O2             | This option is the default for optimisations.  The main distribution of ED2 is routinely tested for bugs that would prevent using the aggressive optimisation; therefore, you can take advantage of option -O3 (see below) for most sub-routines.  |
|-O3             | Enables  -O2  optimizations plus more aggressive optimisations, such as prefetching, scalar replacement, and loop  transformations.  Enables  optimisations for maximum speed, but does not guarantee higher performance.<br><b>Note</b>. In case the compilation is taking extraordinarily long (several hours), you may want to set an additional variable ```F_LOWO_OPTS``` in your include.mk file and use -O2 instead of -O3 (plus the other options used in ```F_OPTS```).  This will compile the files known to take notoriously long to compile with -O3 at lower optimisation level, whilst compiling most subroutines with the most aggressive optimisation.  |

# <a name="gfortran-flags"></a> Useful Fortran compilation flags for GNU (gfortran).

This provides a short summary of compilation options.  Most of the descriptions were taken directly from the GNU compiler manual.  For additional information, type ```man gfortran``` in the computer you plan to run ED2. 

## Required/strongly recommended flags for all compilations


| Flag                               | Description                                     |
|------------------------------------|-------------------------------------------------|
|-fbacktrace      | Displays the source file traceback information (e.g., line numbers and the tree of calls) at run time when a severe error occurs. |
|-ffree-line-length-none | Specifies source files are in free format (as opposed to F77 format), with no line length limit. All code in ED2 uses free format.     |
|-fopenmp         | Generates  multithreaded code based on OpenMP directives.  This is very useful to speed up simulations as it allows patches to be solved in parallel. |
|-frecursive      | Ensures that subroutines can call themselves recursively (ED2 contains a few recursive subroutines).
|-static          | This prevents linking with shared libraries.  Use this in ```F_OPTS``` only (the ED2 library compilation), not ```LOADER_OPTS``` (the ED2 executable compilation).  |

## Debugging flags (KIND_COMP=A)

| Flag                               | Description                                     |
|------------------------------------|-------------------------------------------------|
|-fcheck=all,no-array-temps | Enables all check options, with the exception of whether arguments were copied to temporary storage.  This option will check the following:<ul><li><i>Bounds</i>. Checks on  whether  array  sub-script and substring references are within declared bounds. </li><li><i>Do</i>. Checks for invalid modifications of loop iteration variables</li><li><i>Memory</i>. Checks for valid memory allocation during run-time, including pointers and allocatable variables.</li></ul> |
|-ffpe-trap=invalid,zero,overflow,underflow | This will issue errors whenever a floating point exception occurs.  This includes: invalid values, division by zero, overflow, and underflow.  |
|-fimplicit-none       | Sets the default type of a variable to undefined (IMPLICIT NONE). |
|-finit-integer=-2147483648 | This assigns nearly NaN initial values to all integer variables, which helps identifying variables that were not properly initialised.
|-finit-real=snan  | This assigns NaN initial values to all real variables, which helps identifying variables that were not properly initialised. |
|-Wall                 | Enables commonly used warning options pertaining to questionable programming practices that we believe are easy to avoid.  This currently includes (but is not limited to):<ul><li>Missing ampersand in continued character constants</li>  <li>Type, rank, and other mismatches between formal parameters and actual arguments to functions and subroutines. </li>   <li>Character assignment that would truncate the assigned string.</li>   <li>Implicit conversions that are likely to change the value of the expression after conversion, and implicit conversions between different types and kinds</li>   <li>Procedures that may be called without an explicit interface.</li>   <li> Constant integer division that would truncate its result (e.g., 3/5 evaluates to 0).</li>   <li>"Suspicious" code constructs, which are technically legal but usually indicate coding error.</li>   <li> DO loop with step either 1 or -1 that would yield an underflow or an overflow during iteration of an induction variable of the loop. </li>   <li>User-defined procedure or module procedures that have the same name as an intrinsic.</li>   <li>Unused arguments, parameters, or variables.</li></ul> |
|-Werror                 | Turns all warnings into errors. | 


## Performance flags (KIND_COMP=E)

| Flag                 | Description                                     |
|----------------------|-------------------------------------------------|
|-O2             | This option is the default for optimisations.  The main distribution of ED2 is routinely tested for bugs that would prevent using the aggressive optimisation; therefore, you can take advantage of option -O3 (see below) for most sub-routines.  |
|-O3                   | Enables  -O2  optimizations plus more aggressive optimisations, such as prefetching, scalar replacement, and loop  transformations.  Enables  optimisations for maximum speed, but does not guarantee higher performance.  |
 

# <a name="icc-flags"></a> Useful C compilation flags for Intel (icc).

| Flag                               | Description                                     |
|------------------------------------|-------------------------------------------------|
|-DLITTLE         | Not a native icc option, but this must be provided to compilation instructions, to ensure the code assumes little endian variables. |
|-g                      | Produces symbolic  debug information in the object file.  Useful only if compiling the code for debugging, especially if you plan to use debuggers (```idb```, ```gdb```, ```TotalView```, ```ddd```). |
|-O0 or -O3         | Optimisation level:  the recommended option depends on the intent. <ul><li><b>-O0</b>. Disables all optimisations.  Debugger works much better when the code optimisation is disabled.</li><li><b>-O3</b>. Enables  -O2  optimizations plus more aggressive optimisations, such as prefetching, scalar replacement, and loop  transformations.  Enables  optimisations for maximum speed, but does not guarantee higher performance.  Recommended option for science and high-performance simulations. |
|-qopenmp         | Generates  multithreaded code based on OpenMP directives.  This is very useful to speed up simulations as it allows patches to be solved in parallel.  In some ifort systems, the option may be ``-openmp`` instead of ``-qopenmp``. |
|-static          | This prevents linking with shared libraries.  |
|-traceback       | Displays the source file traceback information (e.g., line numbers and the tree of calls) at run time when a severe error occurs. |

# <a name="gcc-flags"></a> Useful C compilation flags for GNU (gcc).

| Flag                               | Description                                     |
|------------------------------------|-------------------------------------------------|
|-DLITTLE         | Not a native gcc option, but this must be provided to compilation instructions, to ensure the code assumes little endian variables. |
|-g                      | Produces symbolic  debug information in the object file.  Useful only if compiling the code for debugging, especially if you plan to use debuggers (```idb```, ```gdb```, ```TotalView```, ```ddd```). |
|-fopenmp         | Generates  multithreaded code based on OpenMP directives.  This is very useful to speed up simulations as it allows patches to be solved in parallel.  In some ifort systems, the option may be ``-openmp`` instead of ``-qopenmp``. |
|-mtraceback=full      | Displays the source file traceback information (e.g., line numbers and the tree of calls) at run time when a severe error occurs. |
|-O0 or -O3         | Optimisation level:  the recommended option depends on the intent. <ul><li><b>-O0</b>. Disables all optimisations.  Debugger works much better when the code optimisation is disabled.</li><li><b>-O3</b>. Enables  -O2  optimizations plus more aggressive optimisations, such as prefetching, scalar replacement, and loop  transformations.  Enables  optimisations for maximum speed, but does not guarantee higher performance.  Recommended option for science and high-performance simulations. |
|-static          | This prevents linking with shared libraries.  |

# A note about compilers

It is possible that your system has multiple compilers available.  This list has a few points to consider when choosing which compiler to use based on previous experience.  Please mind that things can change over time and some of these remarks may need to be revisited. 
<ul>
<li><b>Speed</b> From former comparisons at the Harvard Cluster, the model takes considerably longer to compile when using ifort and icc, but the simulation runtime is generally faster compared to gfortran/gcc.</li>
<li><b>Debugging</b> None of the compiler settings catch all the bugs or warnings.  When developing the code, it is advisable to compile the code with both ifort/icc and gfortran/gcc using the debugging flags.
   <ul><li>One feature that is unique to ifort is the possibility of generating interfaces.  This capability is very useful when the code development involves changing the list of arguments in functions and subroutines, especially when these functions and subroutine are not contained inside a module.</li></ul>
</li>
<li><b>Portability</b> The GNU compilers (gfortran/gcc) are free, and therefore it is a good practice to ensure that the model can compile and run using these compilers, even when your preferred compilers are ifort/icc.  Whenever a pull request is submitted, GitHub will try to compile the pull request with gfortran, so it is advisable to run tests in gfortran before submitting the pull request.</li>
