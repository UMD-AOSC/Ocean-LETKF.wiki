## Vertical Interpolation from MOM6 to MOM5

### Method 1: Vertical interpolation using a 1-second integration (approximate method)

#### Config for a short-integration
1. Under `[your_dir]/MOM6-examples/ice_ocean_SIS2`, make a dir copy by running  `cp -r OM4_05 OM4_05_rst`
2. We will now emulate the process that you have the restart files `MOM.res.nc`, and you want to remap it to the MOM5-like vertical coordinate (M5VC for short). First clean the directory `rm OM4_05_rst/RESTART/*`
3. We will first provide a MOM5-like vertical coordinate by running `cp /discover/nobackup/cda/swap/forDavid/OM4_05_1second_output/mydz.nc OM4_05_rst/INPUT/`.  
4. Then create the new `diag_table` that allows to output tripolar T/S/U/V on M5VC every time step by running `cp /discover/nobackup/cda/swap/forDavid/OM4_05_1second_output/diag_table_1second_output OM4_05_rst/diag_table`. Note two things for this file:
	1. For the desired output file `m5_hist`, we have `0` behind it,  **which means we request MOM6 to output every time step** (related to `DT` and `DT_THERM`)
	2. We output vars from diag `ocean_model_z5`, `_z5` here means the coordinate we used to emulate M5VC.
5. Set the total length of your model integration in the namelist, by running `cp /discover/nobackup/cda/swap/forDavid/OM4_05_1second_output/input.nml_1second_output OM4_05_rst/input.nml` . For this file:
	1. Under `MOM_input_nml`, `input_filename` now equals `r`, which indicates that we will integrate the model from a restart file `MOM.res.nc` 
	2. Under nml `coupler_nml`, I set the total integration length as 10 seconds, (all `0` except for var `seconds`).
	3. I changed `dt_cpld` & `dt_atmos` to 10. They are required to be dividable by total integration length (**Note** the substeps 1 & 2 here are not available when you run GEOSgcm, since the integration length is controlled by `CAP.rc`. You can set the integration length there as 1 minutes or a shorter integration period if possible. For GEOSgcm, you don't need to change `dt_cpld` & `dt_atmos`. Instead, override `DT` and `DT_THERM` in the `MOM_override`)
6. Copy a sample restart by runnig `cp /discover/nobackup/cda/swap/forDavid/OM4_05_1second_output/MOM.res.nc_saved OM4_05_rst/INPUT/MOM.res.nc` (**Note**: for a 0.25deg run, there are four restart files)
7. Update `MOM_override` by running `cp /discover/nobackup/cda/swap/forDavid/OM4_05_1second_output/MOM_override_1second_output OM4_05_rst/MOM_override`:
	1. Time step `DT` and `DT_THERM` are reset as 1 seconds, so that all diag output will be diags every 1 second.
	2. For the vertical diag, we add a new output vertical coodinate called `z5` (related to diag_file `_z`), and its vertical thickness is read from var `dz` in the nc file `mydz.nc` under `INPUT`

#### Now run the integration
Go into `OM4_05_rst`. Allocate a node `salloc --qos=debug -t 15:00 -N 1 --constraint=mil`. Once allocated, run `mpirun -np 120 ./MOM6`. The integration should finish in 1 minutes.

#### Check output
Under current directory, you will find a nc file called `19000101.m5_hist.nc`, which is the diag using M5VC:
	- Var `z5_l` shows the depth of remapped T/S/U/V.
	- There are 10 time slots, because `total_integration/DT=10`. You can change `DT` and  `DT_THERM` to 10 for only time slot at Forecast time=10seconds.

#### Create Restart file from your background file. 
The background `*_his_*` you pointed to me actually records vars `h/temp/salt/u/v/ave_ssh` at the model vertical level. So once you have a template of your restart file, you can read in those variables from `*_his_*` and output them into the restart file. Then use this revised restart file as input to MOM6.

### Method 2
#### building the utils
1. Go to `[you_mom6_dir]/MOM6-examples/src/MOM6/src` , link the source file:
```
ln -sf /discover/nobackup/cda/swap/forDavid/vertical_remap/src/cda_utils .
```
2. Go to `[you_mom6_dir]/MOM-examples`, then build the utility by running
```
source build/set_env.mom6.bsh && bash /discover/nobackup/cda/swap/forDavid/vertical_remap/compile/cda_utils/vertical_remap/compile/build_mk_cda.sh.mom6 && bash /discover/nobackup/cda/swap/forDavid/vertical_remap/compile/cda_utils/vertical_remap/compile/build_cda.sh.mom6
```
You will find an executable called `vertical_remap` at `[you_mom6_dir]/MOM-examples/build/cda_utils_vertical_remap/vertical_remap`


#### Generate remapped files
1. Create a working dir & go into this dir `mkdir test && cd test`
2. Link static files `ocean_static.nc` & `mydz_m5.nc`
```
ln -sf /discover/nobackup/projects/gmao/soca/sakella/data/grid_info/high_res/ocean_static.nc .
ln -sf /discover/nobackup/cda/swap/forDavid/vertical_remap/mydz_m5.nc .
```
3. Link exec from your MOM6 dir
```
>ln -sf [your_mom6_dir]/MOM6-examples/build/cda_utils_vertical_remap/vertical_remap .
```
All these linked files does not change every time.
4. **Generate a remapping file**, the syntax is
```
./vertical_remap [MOM6_Background] ocean_static.nc mydz_m5.nc NONE
```
For example,
```
./vertical_remap /discover/nobackup/projects/gmao/soca/sakella/data/m2_rply_gold_per/MOM_Output/his_2021_08_01_00.nc ocean_static.nc mydz_m5.nc NONE
```

This should generate a file called `remapped.nc`, which includes vars
```
netcdf remapped {
dimensions:
	lon = 1440 ;
	lat = 1080 ;
	lev = 50 ;
variables:
	double temp(lev, lat, lon) ;
		temp:missing_value = 1.00000002004088e+20 ;
		temp:_FillValue = 1.00000002004088e+20 ;
	double salt(lev, lat, lon) ;
		salt:missing_value = 1.00000002004088e+20 ;
		salt:_FillValue = 1.00000002004088e+20 ;
	double zl(lev) ;
}
```
Check the range of temp and salt:
```
>>> from netCDF4 import Dataset
>>> f = Dataset("remapped.nc")
>>> t = f.variables["temp"][:]
>>> t.min(),
(-2.0273632643249635,)
>>> t.max()
34.99252986422332
>>> s = f.variables["salt"][:]
>>> s.min(), s.max()
(0.0, 40.76981742860785)
```


## Horizontal interpolation && flooding
1. `cp -r /discover/nobackup/cda/swap/forDavid/hinterp_flood [your_dir]`
2. Under `hinterp_flood`, we have
	1. `scripts`: working scripts to do conversion
	2. `grids`: grid files including latlon, landsea mask from MOM5/6
	3. `sample_input`:
		1. `remapped.nc`: vertically remapped T/S file on MOM6 tripolar grids
		2. `his_2021_08_01_00.nc`: we need the SSH var `ave_ssh` in this file
		3. `ocean_barotropic.res.nc`: template file for storing updated MOM5 T/S. **Note**: this file will not be over-written. A copy of template file will be generated, and updated values will be written into this copy.
		4. `ocean_barotropic.res.nc`: template file for storing updated SSH var `eta_t`. The same rule as 3.
	4. `samput_output`:
		1. `ssh_UPDATED.ocean_barotropic.res.nc`: output file storing updated SSH var `eta_t`
		2. `ts_UPDATED.ocean_temp_salt.res.nc`: output file storing updated T/S var `temp/salt`
	5. `check_written_value.ipynb`: used to compare if the horizontally interpolated/flooded value is similar to that on tripolar grids.
3. Generate interpolation weights with `scripts/create_regridder_m6tri_to_m5ll.py`:
	1. modify grid file locations at Lines 5/10/22. 
	2. Run `python3 create_regridder_m6tri_to_m5ll.py` and file `weights_mom6tri_to_mom5ll.nc` will be generated. I put a generated file under `hinterp_flood/grids/weights_mom6tri_to_mom5ll.nc`. 
4. Do the horizontal interpolation and flooding with `scripts/hinterp_flood_tsssh.py`:
	1. Under function `parse_args`, revise vars in Lines 136-150:
		1. `fn_grdin/fn_grdout/fn_regridder`: those are the grid files and interpolation weight file you used & generated in previous step
		2. `fnin_ts` is the remapped T/S file on MOM6 tripolar grids, `fnin_ssh` is the file containing SSH on MOM6 tripolar grids.
		3. `fntpl_ts` & `fntpl_ssh`: template files to store remapped T/S/SSH on MOM5 horizontal grids.
		4. `fnout_ts` & `fnout_ssh`: output files to store remapped T/S/SSH on MOM5 horizontal grids.
		5. You will probably only need to change `fnin_ssh` and `fnin_ts`.
	2. Run `python3 hinterp_flood_tsssh.py`, and it takes a while to generate `fnout_ts` and `fnout_ssh`. Ignore warnings. Sample outputs are shown under `sample_out`:
		1. `ssh_UPDATED.ocean_barotropic.res.nc `
		2. `ts_UPDATED.ocean_temp_salt.res.nc`
5. `ssh_UPDATED.ocean_barotropic.res.nc`  and `ts_UPDATED.ocean_temp_salt.res.nc` are the files to use for ODAS (Eric needs to change their names).
6. You can use `check_written_value.ipynb` to see if the horizontal-interpolation is reasonable (One example at https://gist.github.com/cd10kfsu/c967c103d445570d09e93e55fbc9ebc8). No need to worry about the pattern within the center of land. What we want is to propagate the ocean grids to cover all coastal regions in case there is some land-ocean mask difference between MOM5/6.

