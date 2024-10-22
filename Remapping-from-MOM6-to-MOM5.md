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
