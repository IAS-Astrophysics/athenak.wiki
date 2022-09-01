After building the code, an executable named `athenak` will be created in the `build/src` subdirectory.  To run it, an input file must also be specified on the command line, e.g.

    $ athena -i example.athinput

Examples of input files can be found in the `/inputs` subdirectory.  Input files that work with the built-in test problems can be found in `inputs/tests`.

When the code runs, all output files are created in the current working directory by default. The code will output simulation progress and some diagnosis messages to stdout.

### Command-Line Options
A variety of command-line options have been implemented in AthenaK. The list of the options as well as the code configuration is given by the `-h` switch:

    $ athena -h
    Athena v0.1
    Usage: athena [options] [block/par=value ...]
    Options:
      -i <file>       specify input file [athinput]
      -r <file>       restart with this file
      -d <directory>  specify run dir [current dir]
      -n              parse input file and quit
      -c              show configuration and quit
      -m              output mesh structure and quit
      -h              this help

### Overriding Input Parameters
Some input parameters can be overridden by command-line parameters with the `<parameter_block>/<parameter>=<value>` format. For example, if you want to extend the simulation time limit when restarting,

    > athena -r example.out1.00010.rst time/tlim=100

This feature must be used with caution, because it can cause inconsistency. Also, you cannot change some parameters, such as the sizes of Mesh and MeshBlock. Changing the time or number limit of the simulation or the output parameters is generally safe.