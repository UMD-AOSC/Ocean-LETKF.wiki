### Working flow
```
set_common_oceanmodel() !model_specific/mom6/common_mom6.f90: 
- gridfile
  - grid_x_T ! lon
  - grid_
|
|
process_command_line
|
|
read_avhrr_pathfinder_nc
|
|
center_obs_coords
|
|
read_diag
|
|
write_obs2
```
### Required files

#### input model files

#### input obs files


