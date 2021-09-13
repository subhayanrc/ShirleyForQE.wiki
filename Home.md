Welcome to the ShirleyForQE wiki!

We are using these pages to monitor our progress in adding the Shirley Interpolation Scheme to the QuantumESPRESSO package.

Step 1. Clone and compile the clean version of QE:

$ git clone https://github.com/subhayanrc/ShirleyForQE.git
$ ./configure

Actually, on my system I adopted this tailored configure:
$ ./configure BLAS_LIBS="-lopenblas" LAPACK_LIBS="-L/usr/local/Cellar/openblas/0.3.10_1/lib -lopenblas" SCALAPACK_LIBS="-L/usr/local/Cellar/scalapack/2.1.0_2/lib -lscalapack"

