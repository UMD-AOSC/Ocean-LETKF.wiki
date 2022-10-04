### Flow chart of `obsop`
```
[MISSING] CALL read_input_namelist()  ! model_specific/mom6/input_nml_mom6.f90, used to assign different model configurations. see obs/obsop_adt.f90
set_common_oceanmodel() ! model_specific/mom6/common_mom6.f90: 
  -> initialize_params_model (params_model.f90) ! initialize nij0, nlon2d, nlat2d, 

     -> read various vars

      - gridfile: "MOM.res.nc"
                 dim: nlon <- grid_nlon_name <- "grid_x_T", 
                 dim: nlat <- grid_nlat_name <- "grid_y_T"
                 dim: nlev <- grid_nlev_name <- "zt"
                 
                 -> initialize_vars_model() (model_specific/mom6/common_mom6.f90)
                    ! allocate(lon, lat, lev...)

                 var: lon(nlon)  <- grid_lon_name  <- "lonh"
                 var: lat(nlat)  <- grid_lat_name  <- "lath"
                 var: lev(nlev)  <- grid_lev_name  <- "Layer"
                 var: height(nlon,nlat,nlev) <- grid_h_name <- "h"

      - gridfile3: "ocean_hgrid.nc"
                 var: lon2d(nlon,nlat) <- work2d(1:nlon2d:2,1:nlat2d:2) <- grid_lon2d_name <- "x"
                 var: lat2d(nlon,nlat) <- work2d(1:nlon2d:2,1:nlat2d:2) <- grid_lat2d_name <- "y"
     
      - gridfile2: "ocean_topog.nc"
                 var: depth(nlon,nlat) <- grid_depth_name <- "depth"
                 var: wet(nlon,nlat)   <- grid_wet_name <- "wet"

    -> set_vars_model (vars_model/set_vars_model)
  
|
|
v
process_command_line
|
|
v
read_avhrr_pathfinder_nc
|
|
v
center_obs_coords   ! convert lon range from obs (-180->180) to lon range defined by the model
|
|
v
read_diag
|
|
v
write_obs2 ! common_obs_mom6.f90: output wk(9)
```
### Required files

#### input model files
scratch/INPUT/ocean_topog_Edited.nc: gridfile3, "wet", "depth"

scratch/INPUT/ocean_hgrid.nc: gridfile3, "x", "y"


scratch/ocean_geometry: "lonh", gridfile, "lath"
scratch/INPUT/Layer_coord50.nc: gridfile, "Layer"
#### input obs files


#### find internal vars from MOM6
[src](https://github.com/mom-ocean/MOM6/tree/08c73e44b65ce2a1a2e8f4437ba03921af31e5f2/src)/[diagnostics](https://github.com/mom-ocean/MOM6/tree/08c73e44b65ce2a1a2e8f4437ba03921af31e5f2/src/diagnostics)/MOM_diagnostics.F90


### Units conversion:
read_*.f90: lon: -180 -> 180, temp: K
common_mom6.f90/read_diag: temp: degC

### Record of obs
| name         | lon         | lat       | acutal lat        | var | unit         |
| ------------ | ----------- | --------- | ------------------| --- | ------------ |
| JPL SMAP L2B | -180 -> 180 | -90 -> 90 | [-72.68, 58.19]   | SSS | per thousand |
| JPL SMAP L3  | -180 -> 180 | -90 -> 90 | [-67.625, 74.875] | SSS | per thousand |
|              |             |           |                   |     |              |

