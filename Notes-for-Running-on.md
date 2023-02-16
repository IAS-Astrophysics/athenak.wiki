Every machine has its own idiosyncrasies, especially when running code on GPUs. Below are settings that are known to work on various scientific clusters.

Here the top-level `AthenaK` directory will be denoted `$athenak`, and the relative build directory will be denoted `$build`.

### Flatiron Institute: Rusty (A100 GPU nodes)

##### Configuration and compilation

```
module purge
module load modules/2.1-20230203 slurm cuda/11.8.0 openmpi/cuda-4.0.7
export LD_PRELOAD=/cm/shared/sw/pkg/flatiron/cephtweaks/1.0/lib/libcephtweaks.so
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

module purge
module load modules/2.1-20230203 slurm cuda/11.8.0 openmpi/cuda-4.0.7
export LD_PRELOAD=/cm/shared/sw/pkg/flatiron/cephtweaks/1.0/lib/libcephtweaks.so
export CEPHTWEAKS_LAZYIO=1

srun --cpus-per-task=$SLURM_CPUS_PER_TASK --cpu-bind=cores --gpu-bind=single:2 \
  bash -c "unset CUDA_VISIBLE_DEVICES; \
  $athenak/$build/src/athena <athenak options>"
```

This can be submitted with `sbatch <script>`.

##### Notes

There are 4 GPUs per node, so generally `<tasks> = <nodes> * 4`. The code does not necessarily use all 16 CPUs per task, but this forces the tasks to be bound appropriately to NUMA nodes. The `--gpu-bind=single:2` statement may appear odd (we want 1 task per GPU, not 2), but this is a workaround for a bug in the current Slurm version installed.

Scratch space appropriate for large I/O is under `/mnt/ceph/users/`.