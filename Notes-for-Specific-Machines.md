The software stack on every machine has its own idiosyncrasies, especially on GPU clusters. Below are settings that are known to work (as of the latest update to this page) on the following open-science clusters:


- [OLCF: Frontier (MI250X GPU nodes)](#olcf-frontier-mi250x-gpu-nodes)
- [ALCF: Polaris (A100 GPU nodes)](#alcf-polaris-a100-gpu-nodes)
- [NERSC: Perlmutter (A100 GPU nodes)](#nersc-perlmutter-a100-gpu-nodes)
- [TACC: Stampede2 (Skylake and Ice Lake nodes)](#tacc-stampede2-skylake-and-ice-lake-nodes)
- [TACC: Stampede2 (Knights Landing nodes)](#tacc-stampede2-knights-landing-nodes)
- [Flatiron Institute: Rusty (A100 GPU nodes)](#flatiron-institute-rusty-a100-gpu-nodes)
- [Princeton: Della (A100 GPU nodes)](#princeton-della-a100-gpu-nodes)
- [Princeton: Stellar (Cascade Lake nodes)](#princeton-stellar-cascade-lake-nodes)
- [IAS: Apollo (A100 GPU nodes)](#ias-apollo-a100-gpu-nodes)

In each of the following instructions, the top-level `AthenaK` directory will be denoted `$athenak`, and the relative build directory will be denoted `$build`.

---
### OLCF: Frontier (MI250X GPU nodes)

For reference, consult the [Frontier User Guide](https://docs.olcf.ornl.gov/systems/frontier_user_guide.html#).

##### Building and compiling

```
module restore
module load PrgEnv-cray \
            craype-accel-amd-gfx90a \
            cmake \
            cray-python \
            amd-mixed/5.3.0 \
            cray-mpich/8.1.23 \
            cce/15.0.1
export MPICH_GPU_SUPPORT_ENABLED=1

cd ${athenak}
cmake -Bbuild -DKokkos_ARCH_ZEN3=ON -DKokkos_ARCH_VEGA90A=ON -DKokkos_ENABLE_HIP=ON \
      -DCMAKE_CXX_COMPILER=CC -DCMAKE_EXE_LINKER_FLAGS="-L${ROCM_PATH}/lib -lamdhip64" \
      -DCMAKE_CXX_FLAGS=-I${ROCM_PATH}/include
cd ${build}
make -j

```

##### Running

---
### ALCF: Polaris (A100 GPU nodes)

Here the top-level `AthenaK` directory will be denoted `$athenak`, and the relative build directory will be denoted `$build`.

[Polaris](https://www.alcf.anl.gov/polaris) is a 44 PFLOP HPE Cray supercomputer with compute nodes containing  4x NVIDIA A100s and a single-socket AMD EPYC Zen3 (Milan) CPU 7543P. Note, as of May 2023, the machine has a Slingshot 10 interconnect with Cray MPICH and 100 Gbps injection bandwidth per node. 


It is recommended to set 
```
alias cmake=/soft/buildtools/cmake/cmake-3.23.2/cmake-3.23.2-linux-x86_64/bin/cmake
```
instead of running `module load cmake` whenever you need to remake a build directory. 

##### Configuration and compilation

It is possible to build AthenaK on a login node or a compute node (from an interactive job or a non-interactive script).

```
# module load PrgEnv-nvhpc  # default module, version 21.9 as of Jan 2023. 

# workaround for known issue with nvhpc/21.9 Lmod modulefile (ticket open with HPE Cray):
unset CC
unset F77
unset CXX
unset FC
unset F90

cd ~/athenak
rm -rfd build
mkdir build; cd build
cmake -D Athena_ENABLE_MPI=ON -DKokkos_ENABLE_CUDA=On -DPROBLEM=gr_torus -DKokkos_ARCH_AMPERE80=On -DCMAKE_CXX_COMPILER=$HOME/athenak/kokkos/bin/nvcc_wrapper ..
make -j32
```

Note, the `PrgEnv-nvhpc` will use `nvhpc/21.9` and a bundled CUDA Toolkit version 11.4, by default. `PrgEnv-nvidia` is an essentially equivalent but deprecated module. A user can override the CUDA Toolkit version by executing `module load cudatoolkit-standalone/VV.V.V`

You can also build with `nvcc` wrapping GCC via:
```
module load PrgEnv-gnu
module load cudatoolkit-standalone
```
A reminder: you must run these commands before compilation and before running `mpirun` in PBS job scripts. 

##### Interactive job

All multi-GPU jobs assume that you have a local copy of the script https://github.com/argonne-lcf/GettingStarted/blob/master/Examples/Polaris/affinity_gpu/set_affinity_gpu_polaris.sh in your home directory. This is required to enforce that only 1 distinct GPU device per node is visible to each MPI rank, since the PBS scheduler does not offer such a built-in option (unlike Slurm or IBM LSF). Kokkos 4.x may support MPICH rank discovery and round-robin device assignment with `--kokkos-map-device-id-by=mpi_rank`.

This example is for two nodes and uses the debug queue:
```
qsub -A RadBlackHoleAcc -q debug -I -l select=2:ncpus=64:ngpus=4,walltime=1:00:00,filesystems=eagle:swift

cd ~/athenak/build/src/
export MPICH_GPU_SUPPORT_ENABLED=1

mpiexec -np 1 --ppn 4 -d 16 --cpu-bind numa -env OMP_NUM_THREADS=16 ~/set_affinity_gpu_polaris.sh ./athena -i ../../inputs/grmhd/gr_fm_torus_sane_8_4.athinput
mpiexec -np 2 --ppn 4 -d 16 --cpu-bind numa -env OMP_NUM_THREADS=16 ~/set_affinity_gpu_polaris.sh ./athena -i ../../inputs/grmhd/gr_fm_torus_sane_8_4.athinput
mpiexec -np 4 --ppn 4 -d 16 --cpu-bind numa -env OMP_NUM_THREADS=16 ~/set_affinity_gpu_polaris.sh ./athena -i ../../inputs/grmhd/gr_fm_torus_sane_8_4.athinput
mpiexec -np 8 --ppn 4 -d 16 --cpu-bind numa -env OMP_NUM_THREADS=16 ~/set_affinity_gpu_polaris.sh ./athena -i ../../inputs/grmhd/gr_fm_torus_sane_8_4.athinput
```

##### PBS job script

See https://docs.alcf.anl.gov/polaris/queueing-and-running-jobs/example-job-scripts/ for details.

This example selects 16 nodes; all jobs with >10 nodes must be routed to `prod` queue. Use `debug-scaling` for testing 1 to 10 nodes and `debug` for 1 to 2 nodes. It is highly suggested to specify only the filesystems that are truly required for a particular job's input/output to avoid the job being stuck in the queue if Grand and/or Eagle are down for maintenance. 

```
#!/bin/bash -l
#PBS -l select=16:ncpus=64:ngpus=4:system=polaris
#PBS -l place=scatter
#PBS -l walltime=0:30:00
#PBS -l filesystems=home:grand:eagle
#PBS -q prod
#PBS -A RadBlackHoleAcc

cd ${PBS_O_WORKDIR}

# MPI and OpenMP settings
NNODES=`wc -l < $PBS_NODEFILE`
NRANKS_PER_NODE=$(nvidia-smi -L | wc -l)
NDEPTH=16
NTHREADS=1

NTOTRANKS=$(( NNODES * NRANKS_PER_NODE ))
echo "NUM_OF_NODES= ${NNODES} TOTAL_NUM_RANKS= ${NTOTRANKS} RANKS_PER_NODE= ${NRANKS_PER_NODE} THREADS_PER_RANK= ${NTHREADS}"

export MPICH_GPU_SUPPORT_ENABLED=1
mpiexec -np ${NTOTRANKS} --ppn ${NRANKS_PER_NODE} -d ${NDEPTH} --cpu-bind numa --env OMP_NUM_THREADS=${NTHREADS} -env OMP_PLACES=threads ~/set_affinity_gpu_polaris.sh ./athena -i ../../inputs/grmhd/gr_fm_torus_sane_8_4.athinput
```

This can be submitted with `qsub <script>` from `$HOME/athenak/build/src` on a login node (since we change to that directory via `cd ${PBS_O_WORKDIR}` once the job is launched). 

Some more options that may be useful:
```
#PBS -joe
#PBS -o example.out
#PBS -M <email address>
#PBS -m be
```
By default, the stderr of the job gets put into `<script name>.e<job ID>` and the stdout is written to `<script name>.o<job ID>`. The first option here merges the two streams to `<script name>.o<job ID>`. The second option overrides the default naming scheme to instead call this file `example.out`. The final two options should enable email notifications and the beginning and end of jobs.

---
### NERSC: Perlmutter (A100 GPU nodes)

NERSC Perlmutter's GPU partition is very similar to ALCF Polaris in terms of hardware: an HPE Cray machine, most compute nodes consisting of 4x A100s (40 GB variant) with a single socket AMD EPYC Zen3 (Milan) CPU 7763 (64-core, twice as many as Polaris nodes). However, there are several key differences, especially in the software environment:
- Slingshot 11 interconnect vs. SS10 on Polaris (for now)
- Slurm job scheduler vs. Altair PBS on Polaris
- `PrgEnv-gnu` is default vs. `PrgEnv-nvhpc` on Polaris (along with other default changes)
- Shasta system management stack vs. HPCM on Polaris

These have several implications for compiling and running on Perlmutter.

Note, as of May 2023 the Perlmutter A100s run a CUDA 12.0 hardware driver (525.105.17). AthenaK was tested with CUDA Toolkit 11.7.  

##### Configuration and compilation


##### Interactive job

##### Slurm job script


### TACC: Stampede2 (Skylake and Ice Lake nodes)

Here the top-level `AthenaK` directory will be denoted `$athenak`, and the relative build directory will be denoted `$build`.

##### Configuration and compilation

```
module purge
module load intel/19.1.1 impi/19.0.9 cmake/3.20.2

cmake \
  -D CMAKE_CXX_COMPILER=mpicxx \
  -D Kokkos_ARCH_SKX=On \
  -D Athena_ENABLE_MPI=On \
  [-D PROBLEM=<problem>] \
  -B $build

cd $build
make -j 4
```

##### Slurm script

```
#SBATCH --account <account>
#SBATCH --partition <partition>
#SBATCH --nodes <nodes>
#SBATCH --ntasks <tasks>
#SBATCH --ntasks-per-node <tasks_per_node>
#SBATCH --time <time>

module purge
module load intel/19.1.1 impi/19.0.9 cmake/3.20.2

ibrun $athenak/$build/src/athena <athenak options>"
```

This can be submitted with `sbatch <script>`.

##### Notes

The Skylake nodes on `<partition> = skx-normal` have 48 CPU cores per node, so generally `<tasks_per_node> = 48` and `<tasks> = <nodes> * 48`. For Ice Lake, `<partition> = icx-normal`, and there are 80 cores per node.

The `skx-dev` and `skx-large` queues are also available.

Source code, executables, input files, and scripts can be placed in `$HOME` or `$WORK`. Scratch space appropriate for large I/O is under `$SCRATCH`, though this is regularly purged. Archival should use space on Ranch.

---

### TACC: Stampede2 (Knights Landing nodes)

Here the top-level `AthenaK` directory will be denoted `$athenak`, and the relative build directory will be denoted `$build`.

##### Configuration and compilation

```
module purge
module load intel/19.1.1 impi/19.0.9 cmake/3.20.2

cmake \
  -D CMAKE_CXX_COMPILER=mpicxx \
  -D Kokkos_ARCH_KNL=On \
  -D Athena_ENABLE_MPI=On \
  [-D PROBLEM=<problem>] \
  -B $build

cd $build
make -j 4
```

##### Slurm script

```
#SBATCH --account <account>
#SBATCH --partition normal
#SBATCH --nodes <nodes>
#SBATCH --ntasks <tasks>
#SBATCH --ntasks-per-node <tasks_per_node>
#SBATCH --time <time>

module purge
module load intel/19.1.1 impi/19.0.9 cmake/3.20.2

ibrun $athenak/$build/src/athena <athenak options>"
```

This can be submitted with `sbatch <script>`.

##### Notes

The Knights Landing nodes have 68 CPU cores per node, so generally `<tasks_per_node> = 68` and `<tasks> = <nodes> * 68`.

The `development`, `large`, `long`, and `flat-quadrant` queues are also available.

Source code, executables, input files, and scripts can be placed in `$HOME` or `$WORK`. Scratch space appropriate for large I/O is under `$SCRATCH`, though this is regularly purged. Archival should use space on Ranch.

---

### Flatiron Institute: Rusty (A100 GPU nodes)

Here the top-level `AthenaK` directory will be denoted `$athenak`, and the relative build directory will be denoted `$build`.

##### Configuration and compilation

```
module purge
module load modules/2.1-20230203 slurm cuda/11.8.0 openmpi/cuda-4.0.7
export LD_PRELOAD=/mnt/sw/fi/cephtweaks/lib/libcephtweaks.so
export CEPHTWEAKS_LAZYIO=1

cmake \
  -D CMAKE_CXX_COMPILER=$athenak/kokkos/bin/nvcc_wrapper \
  -D Kokkos_ENABLE_CUDA=On \
  -D Kokkos_ARCH_AMPERE80=On \
  -D Athena_ENABLE_MPI=On \
  [-D PROBLEM=<problem>] \
  -B $build

cd $build
make -j 4
```

##### Slurm script

```
#SBATCH --partition gpu
#SBATCH --constraint a100,ib
#SBATCH --nodes <nodes>
#SBATCH --ntasks <tasks>
#SBATCH --ntasks-per-node 4
#SBATCH --cpus-per-task 16
#SBATCH --gpus-per-task 1
#SBATCH --time <time>

module purge
module load modules/2.1-20230203 slurm cuda/11.8.0 openmpi/cuda-4.0.7
export LD_PRELOAD=/mnt/sw/fi/cephtweaks/lib/libcephtweaks.so
export CEPHTWEAKS_LAZYIO=1

srun --cpus-per-task=$SLURM_CPUS_PER_TASK --cpu-bind=cores --gpu-bind=single:2 \
  bash -c "unset CUDA_VISIBLE_DEVICES; \
  $athenak/$build/src/athena <athenak options>"
```

This can be submitted with `sbatch <script>`.

##### Notes

There are 4 GPUs per node, so generally `<tasks> = <nodes> * 4`. The code does not necessarily use all 16 CPUs per task, but this forces the tasks to be bound appropriately to NUMA nodes. The `--gpu-bind=single:2` statement may appear odd (we want 1 task per GPU, not 2), but this is a workaround for a bug in the current Slurm version installed.

Scratch space appropriate for large I/O is under `/mnt/ceph/users/`.

---

### Princeton: Della (A100 GPU nodes)

Here the top-level `AthenaK` directory will be denoted `$athenak`, and the relative build directory will be denoted `$build`.

##### Configuration and compilation

```
module purge
module load nvhpc/21.5 openmpi/cuda-11.3/nvhpc-21.5/4.1.1 cudatoolkit/11.4

cmake \
  -D CMAKE_CXX_COMPILER=$athenak/kokkos/bin/nvcc_wrapper \
  -D Kokkos_ENABLE_CUDA=On \
  -D Kokkos_ARCH_AMPERE80=On \
  -D Athena_ENABLE_MPI=On \
  [-D PROBLEM=<problem>] \
  -B $build

cd $build
make -j 4
```

##### Slurm script

```
#SBATCH --nodes <nodes>
#SBATCH --ntasks <tasks>
#SBATCH --ntasks-per-node 4
#SBATCH --cpus-per-task 1
#SBATCH --mem-per-cpu 128G
#SBATCH --gres gpu:4
#SBATCH --time <time>

module purge
module load nvhpc/21.5 openmpi/cuda-11.3/nvhpc-21.5/4.1.1 cudatoolkit/11.4

srun -n $SLURM_NTASKS \
  $athenak/$build/src/athena \
  --kokkos-map-device-id-by=mpi_rank \
  <athenak options>
```

This can be submitted with `sbatch <script>`.

##### Notes

There are 4 GPUs per node, so generally `<tasks> = <nodes> * 4`. The memory per CPU should be large enough to place the tasks on different NUMA nodes; it can probably be slightly larger than 128G.

Scratch space appropriate for large I/O is under `/scratch/gpfs/`.

---

### Princeton: Stellar (Cascade Lake nodes)

Here the top-level `AthenaK` directory will be denoted `$athenak`, and the relative build directory will be denoted `$build`.

##### Configuration and compilation

```
module purge
module load intel/2022.2.0 intel-mpi/intel/2021.7.0

cmake \
  -D CMAKE_CXX_COMPILER=mpicxx \
  -D Kokkos_ARCH_SKX=On \
  -D Athena_ENABLE_MPI=On \
  [-D PROBLEM=<problem>] \
  -B $build

cd $build
make -j 4
```

##### Slurm script

```
#SBATCH --nodes <nodes>
#SBATCH --ntasks <tasks>
#SBATCH --ntasks-per-node <tasks_per_node>
#SBATCH --cpus-per-task 1
#SBATCH --time <time>

module purge
module load intel/2022.2.0 intel-mpi/intel/2021.7.0

srun $athenak/$build/src/athena <athenak options>"
```

This can be submitted with `sbatch <script>`.

##### Notes

The Cascade Lake nodes have 96 CPU cores per node, so generally `<tasks_per_node> = 96` and `<tasks> = <nodes> * 96`.

Scratch space appropriate for large I/O is under `/scratch/gpfs/`.

---

### IAS: Apollo (A100 GPU nodes)

Here the top-level `AthenaK` directory will be denoted `$athenak`, and the relative build directory will be denoted `$build`.

##### Configuration and compilation:

```
module load nvhpc/21.5
module load openmpi/cuda-11.3/nvhpc-21.5/4.1.1
module load cudatoolkit/11.4

cmake \
  -D Kokkos_ENABLE_CUDA=On \
  -D Kokkos_ARCH_AMPERE80=On \
  -D CMAKE_CXX_COMPILER=<$athenak/kokkos/bin/nvcc_wrapper> \
  -D Athena_ENABLE_MPI=On \
  [-D PROBLEM=<problem>] \
  -B $build

cd $build
make -j 4
```

##### Example Slurm script:

```
#!/bin/bash

#SBATCH --job-name=<job_name>            # a short name for job
#SBATCH --nodes=1                		     # node count
#SBATCH --ntasks-per-node=4                   # total number of tasks across all nodes
#SBATCH --cpus-per-task=1                       # cpu-cores per task (>1 if multi-threaded tasks)
#SBATCH --gpus-per-task=1                       # gpu-cores per task (>1 if multi-threaded tasks)
#SBATCH --mem-per-cpu=64G                   # memory per cpu-core (4G is default)
#SBATCH --gres=gpu:4                               # number of gpus per node
#SBATCH --time=24:00:00                          # total run time limit (HH:MM:SS)
#SBATCH --output=%x.%j.out                     # output stream
#SBATCH --error=%x.%j.err                        # error stream

module purge
module load nvhpc/21.5
module load openmpi/cuda-11.3/nvhpc-21.5/4.1.1
module load cudatoolkit/11.4

cd <job_directory>
srun -n 4 $athenak/$build/src/athena  --kokkos-map-device-id-by=mpi_rank <athenak options>
```