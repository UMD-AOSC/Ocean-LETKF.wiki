## Preparation
1. Copy dir `/discover/nobackup/cda/swap/forDoruk/M5toM6` to your directory

## Generate the T/S gridded file from M5 ODAS
1. You need to have:
	- MOM5 ODAS T/S analysis on the **latlon** grid
	- MOM5 grid files `grid_spec.nc` on the **latlon** grid
2. A sample data is stored under `M5toM6/sample_data`
3. Generate MOM6 required T/S Z file with the command
```
	# you will need to load a python env with numpy and netCDF4 included
	./convert_m5odas.py [output_file_name] --m5Ana [MOM5_odas_TS_analysis] --m5Grid [MOM5_analysis_grid_info] --m5Date [analysis_date_in_YYYYMMDDHH]
```
For example, under dir `M5toM6`, you can run, 
```
	./convert_m5odas.py --m5Ana sample_data/ocean_temp_salt.res.nc_ana_mean_2015080900 --m5Grid sample_data/grid_spec.nc.mom5_LL1440x721 --m5Date 2015080900
```
The sample log output is
```
cda@discover13:M5toM6>./convert_m5odas.py ts_mom5.nc --m5Ana sample_data/ocean_temp_salt.res.nc_ana_mean_2015080900 --m5Grid sample_data/grid_spec.nc.mom5_LL1440x721 --m5Date 2015080900
./convert_m5odas.py ts_mom5.nc --m5Ana sample_data/ocean_temp_salt.res.nc_ana_mean_2015080900 --m5Grid sample_data/grid_spec.nc.mom5_LL1440x721 --m5Date 2015080900
Namespace(fnOut='/gpfsm/dnb33/cda/swap/forDoruk/M5toM6/ts_mom5.nc', m5Ana='/gpfsm/dnb33/cda/swap/forDoruk/M5toM6/sample_data/ocean_temp_salt.res.nc_ana_mean_2015080900', m5Grid='/gpfsm/dnb33/cda/swap/forDoruk/M5toM6/sample_data/grid_spec.nc.mom5_LL1440x721', m5Date=datetime.datetime(2015, 8, 9, 0, 0), checkOnly=False)
temp: range =  -5.0 32.0
salt: range =  2.0 41.31678771972656
var, range, shape= lat -90.0 90.0 | (721,)
var, range, shape= lon -180.0 179.75 | (1440,)
var, range, shape= depth 5.033549785614014 5395.02294921875 | (50,)
var, range, shape= wet 0.0 1.0000000595789926 | (721, 1440)
var, range, shape= num_levels 0.0 50.0 | (721, 1440)
var, range, shape= olmask 0.0 1.0 | (50, 721, 1440)
levmask4d:  0 0 (1, 50, 721, 1440)
num_levels:  0.0 50.0 (721, 1440)
Final Check: temp range= -3.0776987 32.0
Final Check: salt range= 7.93515 41.316788
Finished genearting T/S file /gpfsm/dnb33/cda/swap/forDoruk/M5toM6/ts_mom5.nc
```
This will generate a netCDF file called `ts_mom5.nc`, which will  with its info as
```
		netcdf ts_mom5 {
		dimensions:
			time = UNLIMITED ; // (1 currently)
			depth = 50 ;
			at = 721 ;
			lon = 1440 ;
	variables:
		double time(time) ;
			time:units = "days since 2015-08-09 00:00:00" ;
			time:calendar = "julian" ;
			time:cartesian_axis = "T" ;
		double depth(depth) ;
			depth:units = "m" ;
			depth:direction = -1 ;
			depth:cartesian_axis = "Z" ;
		double lat(lat) ;
			lat:units = "degrees_north" ;
			lat:cartesian_axis = "Y" ;
		double lon(lon) ;
			lon:units = "degrees_east" ;
			lon:cartesian_axis = "X" ;
		double olmask(depth, lat, lon) ;
			olmask:long_name = "3d land/sea mask, 0=land" ;
		double num_levels(lat, lon) ;
		double wet(lat, lon) ;
		float salt(time, depth, lat, lon) ;
			salt:_FillValue = 9.96921e+36f ;
		float temp(time, depth, lat, lon) ;
			temp:_FillValue = 9.96921e+36f ;
	}
```


## Initialize GFDL MOM6-SIS2
0. Go to your previously built MOM6 dir, and activate your MOM6-related envs (`source MOM6-examples/build/set_env.mom6.bsh`)
1. `cd MOM6-examples/ice_ocean_SIS2`
2. Create a new exp directory: `cp -r OM4_05 OM4_05_from_MOM5 && cd OM4_05_from_MOM5` 
3. Remove all files under `RESTART`
4. Now we start to config MOM6 to use the `ts_mom5.nc` as initial conditions. The configuration files are under `/discover/nobackup/cda/swap/forDoruk/M5toM6/GFDL_MOM6SIS2_config/OM4_05_from_MOM5`, including 4 files. We document the key vars in those 4 files here:
	1. In `input.nml`:
		1. under nml `MOM_input_nml`: let `input_filename`=`n`, which tells the model to initialize the MOM6 from user input file instead of restart files.
		2. under nml `coupler_nml`: 
			1. let `hours=6`, while others be 0. 
			2. let `current_date = 1900, 8, 9, 0, 0, 0`, date for IC
			3. let `dt_cpld = 3600`,`dt_atmos=3600` to run faster
	2. In `diag_table`, note that `temp/salt/u/v` are input using `_z5`, which corresponding to the `z5 Z5 ZSTAR` in `MOM_override`.
	3. In `MOM_input`, we didn't modify anything in this file, but you will need this file to know which parameters needs to be overrided in `MOM_override` 
	4. In `MOM_override`, you need to focus on two parts:
		   1. section under `! Use ts_mom5.nc to initialize MOM6 T/S/h`, which tells MOM6 to initialize T/S from user input file
		   2. section under `! use a vertical coordinate similar to MOM5 for diag output`. We have requested a diagnostic files using the Z* coordinate with its thickness defined in the FILE `mydz.nc`
5. Copy 1) MOM5-like vertical coordinate and 2) **generated TS_file** to the dir `INPUT`. 
```
cp /discover/nobackup/cda/swap/forDoruk/M5toM6/mydz.nc INPUT/
cp /discover/nobackup/cda/swap/forDoruk/M5toM6/[your_generated_ts_file] INPUT/ts_mom5.nc
```
6. allocate 1 milan node: `salloc --qos=debug --constraint=mil -t 15:00 -N 1`
7. Run `mpirun -np 120 ./MOM6` to integrate the model for 6 hours. It should be finished within 5 minutes, and you will see the following files generated:
	   1. `19000809.m5_hist.nc` for diag at MOM5-like vertical coordinate
	   2. `MOM_IC_m5ts.nc` for MOM6 IC converted from `ts_mom5.nc`
	   3. `ocean_geometry.nc` for MOM6 geometry
8. Check the original MOM5 T/S analysis and T/S interpolated to MOM6 grids at https://gist.github.com/cd10kfsu/1cb1033ad41e67170f1311176d386663

## Initialize GEOSgcm MOM6
1. We start to config MOM6 to use the `ts_mom5.nc` as initial conditions. The configuration files are under `/discover/nobackup/cda/swap/forDoruk/M5toM6/GEOSgcm_MOM6_config/025deg_0701_SLES15_ChengDa`, including 4 files. We document the key vars in those 4 files here:
	1. In `input.nml`:
		1. under nml `MOM_input_nml`: let `input_filename`=`n`, which tells the model to initialize the MOM6 from user input file instead of restart files.
	2. In `diag_table`, file called `m5_his%4yr%2mo%2dy%2hr`, with its output using vertical coordinate `_z5`, which corresponding to the `z5 Z5 ZSTAR` in `MOM_override`.
	3. In `MOM_input`, we didn't modify anything in this file, but you will need this file to know which parameters needs to be overrided in `MOM_override` 
	4. In `MOM_override`, you need to focus on sections between `CDA_START` and `CDA_END`
		   1. section under `! Use ts_mom5.nc to initialize MOM6 T/S/h`, which tells MOM6 to initialize T/S from user input file
		   2. section under `! use a vertical coordinate similar to MOM5 for diag output`. We have requested a diagnostic files using the Z* coordinate with its thickness defined in the FILE `mydz.nc`
2. **Modify your GEOSgcm running script (use `gcm_run.j` as an example), so that it copies 1) MOM5-like vertical coordinate and 2) to the dir `scratch/INPUT`** . 
```
cp /discover/nobackup/cda/swap/forDoruk/M5toM6/mydz.nc INPUT/
cp /discover/nobackup/cda/swap/forDoruk/M5toM6/[your_generated_ts_file] INPUT/ts_mom5.nc
```
3. Run your GEOSgcm, and you will get the following outputs under `scratch` if using `gcm_run.j`: 
	1. `his_*.nc`: for your original diag
	2. `m5_his_*.nc` for diag at MOM5-like vertical coordinate
	3. `MOM_IC_m5ts.nc` for MOM6 IC converted from `ts_mom5.nc` (For 1/4 deg run, you might get 4 files)
	4. `ocean_geometry.nc` for MOM6 geometry
4. Check the original MOM5 T/S analysis and T/S interpolated to MOM6 grids for 5-deg at https://gist.github.com/cd10kfsu/61fc21c60696172f1772557fb098b92a. Note the interpolated MOM6 T/S are very coarse. 
5. Check another case using a 0.5deg run for GFDL MOM6-SIS2 at https://gist.github.com/cd10kfsu/1cb1033ad41e67170f1311176d386663.
6. Sample 5-deg GEOSgcm output at /discover/nobackup/cda/swap/forDoruk/M5toM6/GEOSgcm_MOM6_config/025deg_0701_SLES15_ChengDa/sample_output_5deg_geosgcm_10_23