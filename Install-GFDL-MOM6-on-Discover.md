## Install MOM6 on Discover

1. Copy MOM6 src files to your directory & untar 
	```
	cp /discover/nobackup/cda/swap/forDavid/MOM6-examples.tar.gz [your_dir]
	tar -xvf MOM6-examples.tar.gz
	```
	which gives you an directory called `MOM6-examples`
2. Copy build directory to `MOM6-examples`
	```
	cd MOM6-examples
	cp -r /discover/nobackup/cda/swap/forDavid/build build
	```
3. You should be at `MOM6-examples`now. Set envs required for MOM6
	```
	source build/set_env.mom6.bsh
	```
	We will use GNU compiler, and netcdf suite compiled by me. To ensure you have loaded the correct MPI & netcdf version, run
	 ```
	 which mpif90
	 nc-config --all
	 nf-config --all
	 ```
	 which should gives you
	 ```
	 /discover/swdev/gmao_SIteam/MPI/openmpi/4.1.6-SLES15/gcc-13.2.0/bin/mpif90
	... (ensure that the line below has nobackup/cda)
	--libs          -> -L/discover/nobackup/cda/libs/discover-mil/gnu_13.2.0/netcdf-c-4.9.0/lib -lnetcdf
	
    ... (ensure that the line below has nobackup/cda)
    --flibs         -> -L/discover/nobackup/cda/libs/discover-mil/gnu_13.2.0/netcdf-c-4.9.0/lib -lnetcdff -L/discover/nobackup/cda/libs/discover-mil/gnu_13.2.0/zlib-1.2.7/lib -L/discover/nobackup/cda/libs/discover-mil/gnu_13.2.0/hdf5-hdf5-1_13_0/lib -L/discover/nobackup/cda/libs/discover-mil/gnu_13.2.0/netcdf-c-4.9.0/lib -lnetcdf -lnetcdf -ldl -lm
	```
4. Install `fms`:
	```
	bash build/fms.gen_makefile.bsh && bash build/fms.build.bsh
	```
5. Install uncoupled MOM6 `ocean_only` :
	```
	bash build/ocean_only.gen_makefile.bsh && bash build/ocean_only.build.bsh
	```
	If successful, you can find the executable `MOM6` under `build/ocean_only`
6. Install ocean-ice coupled MOM6 `ice_ocean_SIS2`:
	```
	bash build/oceansis2.gen_makefile.bsh && bash build/oceansis2.build.bsh
	```
	If successful, you can find the executable `MOM6` under `build/ice_ocean_SIS2`

### Run a test case using uncoupled MOM6
1. `cd [your_dir]/MOM6-examples/ocean_only/benchmark`
2. Link MOM6 exe here: `ln -sf ../../build/ocean_only/MOM6 .`
3. Create the RESTART directory `mkdir RESTART`
4. Allocate a Milan computing node for 15-minutes: `salloc --qos=debug -N 1 --constraint=mil --time 15:00`
5. Integrate MOM6 by `mpirun -np 48 ./MOM6`. After a few minutes, the program should stop. Besides, you can see `GOLD_IC.nc` generated in the current directory, and `MOM.res.nc` under the dir `RESTART`.


### Run a 0.5deg test case using the coupled MOM6-SIS2
1. Create link for 0.5deg ocean-ice run: `cd [your_dir]/MOM6-examples && ln -sf /discover/nobackup/cda/swap/MOM6_aux .datasets`
2. `cd ice_ocean_SIS2/OM4_05`, Now `ls -al INPUT/*`, which should show that all data are corrected linked.
3. Under `OM4_05`, get MOM6 exe by running `ln -sf ../../build/ice_ocean_SIS2/MOM6 .`
4. Allocate a Milan computing node for 20-minutes: `salloc --qos=debug --ntasks=126 --time 20:00 --constraint=mil`
5. `mkdir RESTART`
6. Integrate MOM6 by `mpirun -np 126 ./MOM6`. Within 5 minutes, the integration will finish.