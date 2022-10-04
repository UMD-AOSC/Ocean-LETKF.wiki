### Flow chart of `letkf`
```
CALL initialize_mpi
|
|
CALL read_input_namelist
|
|
CALL set_common_oceanmodel
|
|
CALL set_common_mpi_oceanmodel
|
|
CALL set_letkf_obs
|
|
CALL read_ens_mpi(guesf,nbv,gues3d,gues2d)
|
|
if (DO_WRITE_ENS_MEAN_SPRD) then
    ...
    CALL write_ensmspr_mpi('gues',nbv,gues3d,gues2d)
endif
|
|
CALL das_letkf(gues3d,gues2d,anal3d,anal2d)
|
|
CALL write_ens_mpi('anal',nbv,anal3d,anal2d)
|
|
if (DO_WRITE_ENS_MEAN_SPRD) then
    ...
    CALL write_ensmspr_mpi('anal',nbv,anal3d,anal2d)
endif
```
### required MOM6 states by `letkf`