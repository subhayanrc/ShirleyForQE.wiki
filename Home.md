Welcome to the ShirleyForQE wiki!

We are using these pages to monitor our progress in adding the Shirley Interpolation Scheme to the QuantumESPRESSO package.

Step 1. Clone and compile the clean version of QE:

$ git clone https://github.com/subhayanrc/ShirleyForQE.git
$ ./configure

Actually, on my system I adopted this tailored configure:
$ ./configure BLAS_LIBS="-lopenblas" LAPACK_LIBS="-L/usr/local/Cellar/openblas/0.3.10_1/lib -lopenblas" SCALAPACK_LIBS="-L/usr/local/Cellar/scalapack/2.1.0_2/lib -lscalapack"

gfortran on my Mac is derived from gcc version 11.2.0 (Homebrew GCC 11.2.0) and had some issues with legacy fortran embedded in QE. The following flags helped overcome these in make.inc:
FFLAGS = -O3 -g -w -fallow-argument-mismatch -ffree-line-length-none
(-O3 and -g were already placed there by configure; argument mismatch refers to untyped, overloaded functions or subroutines that in the past have leveraged fortrans passing addresses rather than objects; and there were some extra long lines that setting none for the free-line-length helped with - annoyingly, my version of gfortran doesn't have a man page in this installation).


