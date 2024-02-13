We can use LAMMPS's minimization coordinates to create initial data for our BDX simulations. 

A sample LAMMPS configuration file is the following for a system of 256 LJ spheres:

```
units lj
dimension 3
atom_style atomic
pair_style lj/cut 2.5
boundary p p p
region simulation_box block -12 12 -12 12 -16 16
create_box 1 simulation_box
create_atoms 1 random 256 341341 simulation_box
mass 1 1
pair_coeff 1 1 1.0 1.0
thermo 16
thermo_style custom step temp pe ke etotal press
minimize 0.0009765625  9.5367431640625e-07 4096 65536
write_data coords.data
```

We have written the configuration file based on the [LAMMPS Tutorial](https://lammpstutorials.github.io/sphinx/build/html/tutorials/level1/lennard-jones-fluid.html). For an explanation of the configuration file options please consult the referenced tutorial.

Then, we can proceed to execute the LAMMPS application to obtain the minimized coordinates via:

```
mpiexec -np 2 lmp_mpi -in config.lmp
```

where `config.lmp` is the name we have chosen for the LAMMPS configuration file

The minimized coordinates are written to `coords.data` as instructed in the config file.