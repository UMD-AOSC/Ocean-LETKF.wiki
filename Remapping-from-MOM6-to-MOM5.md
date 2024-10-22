
## the whole flow
1. Vertical remapping from MOM6 native vertical coordinates to MOM5 native vertical coordinates on tripolar grids.
2. Horizontally interpolation & flooding from MOM6 tripolar grids to MOM5 latlon grids.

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
		1. `remapped.nc`: vertically remapped T/S file on MOM6 tripolar grids, generated by previous section.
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

## Vertical coordinate misalignment between MOM5 ODAS / MOM6
```
level_number, MOM6_remapped_vertical_depth, MOM5_vertical_depth, difference, %

 cell center depth comparison
lev 00, 5.0335, 5.0335, 0.0000, 0.0000
lev 01, 15.1135, 15.1006, 0.0129, 0.0854
lev 02, 25.2245, 25.2194, 0.0051, 0.0202
lev 03, 35.3781, 35.3585, 0.0197, 0.0557
lev 04, 45.5911, 45.5764, 0.0147, 0.0324
lev 05, 55.8862, 55.8532, 0.0329, 0.0589
lev 06, 66.2949, 66.2617, 0.0332, 0.0500
lev 07, 76.8611, 76.8028, 0.0583, 0.0758
lev 08, 87.6450, 87.5770, 0.0681, 0.0776
lev 09, 98.7299, 98.6233, 0.1066, 0.1080
lev 10, 110.2306, 110.0962, 0.1344, 0.1219
lev 11, 122.3045, 122.1067, 0.1978, 0.1618
lev 12, 135.1676, 134.9086, 0.2590, 0.1916
lev 13, 149.1139, 148.7466, 0.3673, 0.2463
lev 14, 164.5417, 164.0538, 0.4879, 0.2965
lev 15, 181.9854, 181.3125, 0.6730, 0.3698
lev 16, 202.1539, 201.2630, 0.8909, 0.4407
lev 17, 225.9714, 224.7773, 1.1941, 0.5284
lev 18, 254.6161, 253.0681, 1.5480, 0.6080
lev 19, 289.5444, 287.5508, 1.9936, 0.6885
lev 20, 332.4828, 330.0078, 2.4751, 0.7444
lev 21, 385.3660, 382.3651, 3.0010, 0.7787
lev 22, 450.2000, 446.7263, 3.4737, 0.7716
lev 23, 528.8486, 524.9824, 3.8662, 0.7311
lev 24, 622.7702, 618.7031, 4.0670, 0.6531
lev 25, 732.7702, 728.6921, 4.0781, 0.5565
lev 26, 858.8486, 854.9935, 3.8550, 0.4489
lev 27, 1000.2000, 996.7153, 3.4847, 0.3484
lev 28, 1155.3660, 1152.3761, 2.9899, 0.2588
lev 29, 1322.4828, 1319.9967, 2.4861, 0.1880
lev 30, 1499.5444, 1497.5619, 1.9825, 0.1322
lev 31, 1684.6161, 1683.0573, 1.5589, 0.0925
lev 32, 1875.9714, 1874.7882, 1.1832, 0.0631
lev 33, 2072.1539, 2071.2520, 0.9019, 0.0435
lev 34, 2271.9854, 2271.3232, 0.6621, 0.0291
lev 35, 2474.5416, 2474.0430, 0.4987, 0.0202
lev 36, 2679.1139, 2678.7571, 0.3568, 0.0133
lev 37, 2885.1676, 2884.8979, 0.2697, 0.0093
lev 38, 3092.3046, 3092.1172, 0.1874, 0.0061
lev 39, 3300.2306, 3300.0859, 0.1447, 0.0044
lev 40, 3508.7299, 3508.6331, 0.0968, 0.0028
lev 41, 3717.6450, 3717.5671, 0.0779, 0.0021
lev 42, 3926.8611, 3926.8127, 0.0483, 0.0012
lev 43, 4136.2949, 4136.2515, 0.0435, 0.0011
lev 44, 4345.8862, 4345.8638, 0.0225, 0.0005
lev 45, 4555.5911, 4555.5659, 0.0251, 0.0006
lev 46, 4765.3782, 4765.3687, 0.0095, 0.0002
lev 47, 4975.2246, 4975.2095, 0.0151, 0.0003
lev 48, 5185.1135, 5185.1108, 0.0027, 0.0001
lev 49, 5395.0334, 5395.0229, 0.0105, 0.0002
==================================================
 interface comparison
lev 00, 10.0671, 10.0671, 0.0000, 0.0000
lev 01, 20.1600, 20.1600, 0.0000, 0.0000
lev 02, 30.2889, 30.2889, 0.0000, 0.0000
lev 03, 40.4674, 40.4674, 0.0000, 0.0000
lev 04, 50.7148, 50.7148, 0.0000, 0.0000
lev 05, 61.0575, 61.0575, 0.0000, 0.0000
lev 06, 71.5323, 71.5323, 0.0000, 0.0000
lev 07, 82.1899, 82.1899, 0.0000, 0.0000
lev 08, 93.1001, 93.1001, 0.0000, 0.0000
lev 09, 104.3597, 104.3597, 0.0000, 0.0000
lev 10, 116.1014, 116.1014, 0.0000, 0.0000
lev 11, 128.5076, 128.5076, 0.0000, 0.0000
lev 12, 141.8276, 141.8276, 0.0000, 0.0000
lev 13, 156.4002, 156.4002, 0.0000, 0.0000
lev 14, 172.6831, 172.6831, 0.0000, 0.0000
lev 15, 191.2877, 191.2877, 0.0000, 0.0000
lev 16, 213.0201, 213.0201, 0.0000, 0.0000
lev 17, 238.9227, 238.9227, 0.0000, 0.0000
lev 18, 270.3095, 270.3095, 0.0000, 0.0000
lev 19, 308.7793, 308.7793, 0.0000, 0.0000
lev 20, 356.1864, 356.1864, 0.0000, 0.0000
lev 21, 414.5457, 414.5457, 0.0000, 0.0000
lev 22, 485.8544, 485.8544, 0.0000, 0.0000
lev 23, 571.8428, 571.8428, 0.0000, 0.0000
lev 24, 673.6976, 673.6976, 0.0000, 0.0000
lev 25, 791.8428, 791.8428, 0.0000, 0.0000
lev 26, 925.8544, 925.8544, 0.0000, 0.0000
lev 27, 1074.5457, 1074.5457, 0.0000, 0.0000
lev 28, 1236.1864, 1236.1864, 0.0000, 0.0000
lev 29, 1408.7793, 1408.7793, 0.0000, 0.0000
lev 30, 1590.3096, 1590.3096, 0.0000, 0.0000
lev 31, 1778.9227, 1778.9227, 0.0000, 0.0000
lev 32, 1973.0201, 1973.0201, 0.0000, 0.0000
lev 33, 2171.2876, 2171.2876, 0.0000, 0.0000
lev 34, 2372.6831, 2372.6831, 0.0000, 0.0000
lev 35, 2576.4001, 2576.4001, 0.0000, 0.0000
lev 36, 2781.8276, 2781.8276, 0.0000, 0.0000
lev 37, 2988.5076, 2988.5076, 0.0000, 0.0000
lev 38, 3196.1016, 3196.1016, 0.0000, 0.0000
lev 39, 3404.3596, 3404.3596, 0.0000, 0.0000
lev 40, 3613.1001, 3613.1001, 0.0000, 0.0000
lev 41, 3822.1899, 3822.1899, 0.0000, 0.0000
lev 42, 4031.5322, 4031.5322, 0.0000, 0.0000
lev 43, 4241.0576, 4241.0576, 0.0000, 0.0000
lev 44, 4450.7148, 4450.7148, 0.0000, 0.0000
lev 45, 4660.4673, 4660.4673, 0.0000, 0.0000
lev 46, 4870.2891, 4870.2891, 0.0000, 0.0000
lev 47, 5080.1602, 5080.1602, 0.0000, 0.0000
lev 48, 5290.0669, 5290.0669, 0.0000, 0.0000
lev 49, 5500.0000, 5500.0000, 0.0000, 0.0000
```