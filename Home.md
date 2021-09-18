Welcome to the ShirleyForQE wiki!

We are using these pages to monitor our progress in adding the Shirley Interpolation Scheme to the QuantumESPRESSO package.

### Step 1. Clone and compile the clean version of QE:

$ git clone https://github.com/subhayanrc/ShirleyForQE.git
$ ./configure

Actually, on my Macbook, I adopted this tailored configure:
$ ./configure BLAS_LIBS="-lopenblas" LAPACK_LIBS="-L/usr/local/Cellar/openblas/{use your specific version}/lib -lopenblas" SCALAPACK_LIBS="-L/usr/local/Cellar/scalapack/{your version}/lib -lscalapack"

gfortran on my Mac is derived from gcc version 11.2.0 (Homebrew GCC 11.2.0) and had some issues with legacy fortran embedded in QE. The following flags helped overcome these in make.inc:
FFLAGS = -O3 -g -w -fallow-argument-mismatch -ffree-line-length-none
(-O3 and -g were already placed there by configure; argument mismatch refers to untyped, overloaded functions or subroutines that in the past have leveraged fortrans passing addresses rather than objects; and there were some extra long lines that setting none for the free-line-length helped with - annoyingly, my version of gfortran doesn't have a man page in this installation).

The local installation of fftw had files placed in /usr/local/include which isn't included by default, so I added this to IFLAGS in make.inc.

On our cluster resources, I opted for loading an Intel compiler (module load intel/2020.1.024.par) and ran configure with these options:

$ configure F77=ifort F90=ifort MPIF90=mpiifort CC=icc

This defined only BLAS:
BLAS_LIBS      =   -lmkl_intel_lp64  -lmkl_sequential -lmkl_core
and left LAPACK_LIBS and SCALAPACK_LIBS blank. I will need scalapack ultimately for the SHIRLEY codes. Also, there was no fft found. I can recompile later including fftw or similar.

Tests on both systems in PW/examples ran fine with no discrepancies.

### Step 2. Add corerepair directory

$ mkdir corerepair
 
$ cd corerepair

From the current Foundry git repo clone I copied over the Makefile and *.f90 contents of the latest Shirley/corerepair directory (branch called overlap).
I needed to check the dependencies.

$ cd .. (back to root directory of QE)

$ install/makedeps.sh -addson corerepair ../Modules

This creates a make.depend in the corerepair directory.

Most of this code could remain the same. I updated the Makefile to reflect the current standard in QE for referring to modules and object files from other folders. The main edits were to addlocalproj_upf.f90 which needs to read and write UPF files. I re-used the read_upf routine from ../Modules and the only remaining write_upf_v1 routine from ../upftools. There is some complicated back and forth between different data representations of the UPF user-defined type but it works. I tested corevalence_position.x and valence_overlap.x and they seems to be working too. I don't have an input file to test valence_corepair.x which is for momentum matrix elements from an old optical absorption code.

### Step 3. SHIRLEY




