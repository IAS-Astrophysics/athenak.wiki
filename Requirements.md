AthenaK is designed to use as few external libraries as possible, enabling hermetic builds.  The minimum set of requirements to build AthenaK on an x86 processor are:

* cmake (version 3.0 or later)
* C++17 or later compiler

Additional, optional requirements include:

* MPI (for distributed memory parallelism on CPUs or GPUs)
* CUDA toolkit (for NVidia GPUs) and CUDA-aware MPI (if running on multiple GPUs)