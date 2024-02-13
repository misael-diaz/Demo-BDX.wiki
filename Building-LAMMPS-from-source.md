These are the steps that were performed to install LAMMPS in the HPC cluster. Do not use this as a guide to install anywhere instead consult LAMMPS [documentation](https://docs.lammps.org/Build.html). I am writing this only for documentation purposes.

We start by cloning the LAMMPS GitHub repository via:

```
git clone git@github.com:lammps/lammps.git
```

LAMMPS requires MPI so we have to make sure that it is available during compilation.
The HPC cluster uses modules so we need to load the MPI module that we want to use to build LAMMPS, I prefer MPICH's MPI implementation so I used the following command to load it:

```
module load mpich/3.1.4
``` 

To build LAMMPS from source all we had to do was to use GNU Make:

```
make mode=shared -j 8 mpi
```

where shared means that the library is linked during runtime, note that we requested 8 threads to speed up the compilation. (To build the static library just omit the mode because this is the default.)

Upon a successful build the LAMMPS executable can be found in `lammps/src/lmp_mpi` and the shared library can be found in `lammps/src/Obj_shared_mpi/liblammps_mpi.so`.

We used this info to create a modulefile for LAMMPS in the HPC:

```
#%Module 1.0
#
prepend-path --delim { } LDFLAGS      -L/work/ucordova/mdiaz/repos/lammps/src/Obj_shared_mpi
prepend-path		LD_LIBRARY_PATH /work/ucordova/mdiaz/repos/lammps/src/Obj_shared_mpi
prepend-path		PATH /work/ucordova/mdiaz/repos/lammps/src
```