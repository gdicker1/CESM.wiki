Follow these steps to have a run that will build and run successfully

1. Clone this repo.
```
git clone https://github.com/gdicker1/cesm.git
```

2. Go into the repo and checkout the development branch.
```
cd cesm
git checkout develop
```

3. Copy the files in `cime_userconfig` to a `.cime` directory in your `HOME`. This allows CIME to pick up the machine specifications for Casper.
```
mkdir ~/.cime
cp cime_userconfig/* ~/.cime
```

4. Clone the external modules/repos.
```
./manage_externals/checkout_externals -o
```

5. Modify the FMS Makefile so NETCDF modules get included. If this isn't done, the build will complain about not being able to find `diag_grid_mod.mod` and there will be an empty `-I` flag.
    * From the the repo directory edit `libraries/FMS/Makefile.cesm`
    * Go to line 160 and change from the first code block to the second.
```
FFLAGS += -I$(INC_NETCDF)
CFLAGS += -I$(INC_NETCDF)
```
```
ifeq ($(NETCDF_SEPARATE), false)
  FFLAGS += -I$(INC_NETCDF)
  CFLAGS += -I$(INC_NETCDF)
else
  FFLAGS += -I$(INC_NETCDF_C) -I$(INC_NETCDF_FORTRAN)
  CFLAGS += -I$(INC_NETCDF_C) -I$(INC_NETCDF_FORTRAN)
endif
```

6. Create a new case. `cmom_test` can be substituted with some other name if you have multiple cases. Note that even if a case was created in a different repo, if they have the same name, there will be a conflict in you scratch directory.
```
cd cime/scripts
./create_newcase --machine casper --compiler pgi --mpilib openmpi --case cmom_test --compset CMOM --res T62_t061 --run-unsupported --walltime 00:30:00 --project NTDD0002
```

7. Go into your case directory and modify `env_mach_pes.xml` and change every 36 to a 4 and every 108 to 8. Also turn off the diagnostic job.
```
cd cmom_test
vim env_mach_pes.xml
./xmlchange DOUT_S=False
```
    * If you run `./preview_run` at this point, it should look similar to the following:
```
CASE INFO:
  nodes: 1
  total tasks: 12
  tasks per node: 12
  thread count: 1

BATCH INFO:
  FOR JOB: case.run
    ENV:
      module command is /glade/u/apps/dav/opt/lmod/7.7.29/libexec/lmod python purge
      module command is /glade/u/apps/dav/opt/lmod/7.7.29/libexec/lmod python load ncarenv/1.3
      module command is /glade/u/apps/dav/opt/lmod/7.7.29/libexec/lmod python use /glade/work/cponder/SHARE/Modules/Latest /glade/work/cponder/SHARE/Modules/Legacy --append /glade/work/cponder/SHARE/Modules/Bundles --append /glade/work/cponder/SHARE/Modules/PGI+OpenMPI/2
019-11-08
      module command is /glade/u/apps/dav/opt/lmod/7.7.29/libexec/lmod python unuse /glade/u/apps/dav/modulefiles/default/openmpi/3.1.2/intel/17.0.1 /glade/u/apps/dav/modulefiles/default/intel/17.0.1 /glade/u/apps/dav/modulefiles/default/compilers
      module command is /glade/u/apps/dav/opt/lmod/7.7.29/libexec/lmod python load PrgEnv/PGI+OpenMPI/2019-11-08 pgi/19.10 openmpi/3.1.4 pio/2_4_4
      Setting Environment MODULEPATH=/glade/work/cponder/SHARE/Modules/Legacy:/glade/work/cponder/SHARE/Modules/Latest:/glade/u/apps/dav/modulefiles/default/idep:/glade/work/cponder/SHARE/Modules/Bundles:/glade/work/cponder/SHARE/Modules/PrgEnv/PGI+OpenMPI/2019-11-08
      Setting Environment OMP_STACKSIZE=256M
      Setting Environment TMPDIR=/glade/scratch/gdicker
      Setting Environment MPI_TYPE_DEPTH=16
      Setting Environment CESMDATAROOT=/glade/p/cesmdata/cseg
      Setting Environment MPI_IB_CONGESTED=1
      Setting Environment NETCDF_C_PATH=/glade/work/cponder/SHARE/Utils/NetCDF-C/4.7.2/PGI-19.10_OpenMPI-3.1.4_PNetCDF-1.12.0_HDF5-1.10.5
      Setting Environment NETCDF_FORTRAN_PATH=/glade/work/cponder/SHARE/Utils/NetCDF-F/4.5.2/PGI-19.10_OpenMPI-3.1.4_NetCDF-C-4.7.2
      Setting Environment OMP_NUM_THREADS=1

    SUBMIT CMD:
      sbatch --time 00:30:00 -p dav --gres=gpu:v100:4 --account NTDD0002 --mem=0 --reservation=TDD_MPAS .case.run --resubmit

    MPIRUN (job=case.run):
      mpirun  -np 12 /glade/scratch/gdicker/cmom_BuildTest/bld/cesm.exe   >> cesm.log.$LID 2>&1
```

8. Run `case.setup` and then modify `Macros.make`. In `Macros.make` go to line 19 and, below that line, add `FFLAGS := $(FFLAGS) -I$(EXEROOT)/ocn/obj/FMS`
```
./case.setup
vim Macros.make
```

9. Rerun the setup and start the build.
```
./case.setup --reset
./case.build
```

10. If the build succeeds, submit the case.
```
./case.submit
```
