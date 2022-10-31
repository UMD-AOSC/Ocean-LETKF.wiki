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
CALL set_common_mpi_oceanmodel  ! set local geo vars
|
|
CALL set_letkf_obs
|
     obsTTNNN.dat
     123456789012

     TT = islot
     NNN = member
|
|
CALL read_ens_mpi(guesf,nbv,gues3d,gues2d) ! common_mpi_mom6.f90
|
|
   read_ens_mpi(file, nbv, v3d, v2d)
        |
        |
        | REAL(r_sngl), ALLOCATABLE :: v3dg(:,:,:,:) ! (nlon,nlat,nlev,nv3d)
        | REAL(r_sngl), ALLOCATABLE :: v2dg(:,:,:) !(nlon,nlat,nv2d)
        |     
		--- common_mom6.f90::read_restart(filename,v3dg,v2dg,2)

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
### Introduction of `letkf` related models
- `vars_letkf.f90`: variable localization
- `params_letkf.f90`: 
	- vertical localization seeting
	- multiplicative and additive inflation
	- `DO_` flags for LETKF
- `letkf_tools.f90`: 
	- subroutine `das_letkf`
- `letkf_obs.f90 <- letkf_obs.f90.new`: 
	- subroutine `set_letkf_obs`
- `letkf_local.f90 <- letkf_local.f90.kdtree`

### Namelists used by `letkf`: 

#### `params_obs_nml`
```
  NAMELIST /params_obs_nml/   obs1nrec , &  ! number of records in obs.dat type file, 
                                            ! <- obs/params_obs.f90 [default: 6]
                              obs2nrec      ! number of records in obs2.dat type file
                                            ! <- obs/params_obs.f90 [default: 9] 
```

#### `params_letkf_nml`
- All namelists stored in the file `input_nml_oceanmodel.f90`
- Variables stored in `params_letkf.f90`
```    
  NAMELIST /params_letkf_nml/ nbv, &                 ! [default: 56] Number of ensemble members
                                                     ! <- common_mpi_mom6.f90 / params_letkf.f90
                              nslots, &              ! [default: 5] Number of time slots for 4D assimilation
                                                     !
                                                     !
                                                     ! <- params_letkf.f90_START----
                              nbslot, &              ! [default: 5] Index of base timeslot (time at which to form analysis)
                              sigma_obs, &           ! [default: 720.d3] Sigma-radius (half-width) for horizontal localization at the equator (m)
                              sigma_obs0, &          ! [default: 200.d3] Sigma-radius for horizontal localization at the poles (m)
                              sigma_obsv, &          ! [default: 1.d0] Sigma-radius for vertical localization (m)
                              sigma_obst, &          ! [default: 5.d0] Sigma-radius for temporal localization (not activated)
                              gross_error, &         ! [default: 3.d0] number of standard deviations for quality control (all outside removed)
                              DO_WRITE_ENS_MEAN_SPRD, & ! [default: .false.] logical flag to write the ensemble mean and spread for the forecast and analysis fields
                              DO_DRIFTERS, &         ! logical flag to do lagrangian drifters assimilation
                              DO_ALTIMETRY, &        ! logical flag to do altimetry data assimilation
                              DO_SLA, &              ! logical flag to use SLA for altimetry
                              DO_ADT, &              ! logical flag to use Absolute Dynamic Topography (ADT) for altimetry
                              DO_NO_VERT_LOC, &      ! [default: .true.] logical flag to skip all vertical localization and project weights (default)
                              DO_MLD, &              ! logical flag to use 2-layer vertical localization: (1) SFC and mixed layer, (2) below mixed layer
                              DO_MLD_MAXSPRD, &      ! logical flag to use maximum spread instead of mixed layer depth do to steps for DO_MLD
                              DO_REMOVE_65N, &       ! option to remove points above 65ÂN in letkf instead of in observation operators
                              DO_QC_MEANDEP, &       ! option to quality control observations based on mean departure
                              DO_QC_MAXDEP, &        ! option to quality control observation based on maximum departure across ensemble members
                              DO_UPDATE_H, &         ! option to update model layer thicknesses based on assimilation of observations
                              localization_method, & ! [default: 1] localization method to be used in letkf_local.f90
                              cov_infl_mul, &        ! multiplicative inflation factor (default=1.0, i.e. none)
                              sp_infl_add            ! additive inflation factor (default none)
                                                     ! <- params_letkf.f90_END---

```

### required MOM6 states by `letkf`
```
common_mom6.f90::read_restart(filename,v3dg,v2dg,2)

rsrt_tsbase, rsrt_uvbase, rsrt_hbase
rsrt_lon_name, rsrt_lat_name, rsrt_lev_name
rsrt_temp_name, rsrt_salt_name
rsrt_u_name, rsrt_v_name
rsrt_h_name, rsrt_ssh_name

```


`mom6/params_model.f90::nv3d=5 ! u,v,t,s,h            !(OCEAN)`
`mom6/params_model.f90::nv2d=5 ! ssh,sst,sss,eta,mld  !(OCEAN) !(ALTIMETRY)`

| Var | restart var name | dim| mapping to LETKF | when is this var updated|   
| --- | ---------------- | --|---------------- | ----------------------- | 
| t   | rsrt_temp_name   |v3d(nlon,nlat,nlev,nv3d) |iv3d_t           | always updated          |   
| s   | rsrt_salt_name   |v3d(nlon,nlat,nlev,nv3d) |iv3d_s           | always updated          |   
| h   | rsrt_h_name      |v3d(nlon,nlat,nlev,nv3d) |id3d_h           | `letkf/params_letkf.f90::DO_UPDATE_H=.true.` <br /> `[default] DO_UPDATE_H=.fasle.`   |  
| u   | rsrt_u_name      |v3d(nlon,nlat,nlev,nv3d) |id3d_u           | always updated          |   
| v   | rsrt_u_name      |v3d(nlon,nlat,nlev,nv3d) |id3d_v           | always updated          | 
| ssh | rsrt_ssh_name    |v2d(nlon,nlat,nv2d) |id2d_ssh         | `letkf/params_letkf.f90::DO_ALTIMETRY=.true.` <br /> `[default] DO_ALTIMETRY=.false.`                        |    

 
**Note**: `obsop` uses `diag` while `letkf` uses `restart`. Unlike `obsop`, `letkf` does not read in any `v2d` variables  except `v2d(:,:,id2d_ssh)`. This means  `v2d(:,:,id2d_var)=0`  except `id2d_ssh`, and `v3d(:,:,:,iv3d_h)=0 if DO_UPDATE_H=.false.`.


