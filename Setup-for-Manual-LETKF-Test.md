Setup:  

This assumes you have 4 model output timesteps, and are analyzing at step 4:  
  
#(Before you get here:  
# We've run model_prep.ksh for all members  
# We've run model.ksh for all members  

# This is the letkf_prep.ksh processing:  

cd EXPERIMENT_WORK_DIRECTORY/  

1) Observation files  
mkdir work_obs  
mkdir work_obs/01  
mkdir work_obs/02  
...  
mkdir work_obs/20  
  
cd work_obs/01  
ln -f <forecast files for member 01> .  
ln -f <observation data for this day> .  
./obsop_XXX.x -gues <forecast filename HEADER, not full filename> -obs <obs file name>  

# e.g., run observation operator for temperature obs:  
    ${exec_command}$OBSOPexe_T -obsin obsin_t.nc -obsout obsout_t.dat -gues gs${ISLOT2}$MEM3  

# This should have generated the obs04001.dat file  
  
mv obsout_t.dat EXPERIMENT_WORK_DIRECTORY/obs04001.dat  

# same for members 02...20  
# will get obs04002.dat ... obs04020.dat  

2) Forecast files  
# Only need the time for new initial conditions  
# i.e.  
ln -f forecast_RESTART_file_mem01_00z.nc gs04001.cice5_model.res.nc  
... (do for all members)  


3) Analysis template files  
# DEFINATELY COPY  
cp forecast_RESTART_file_mem1_00z.nc anal001.cice5_model.res.nc  
... (do for all members)  

# (This part is after letkf_prep.ksh, i.e. letkf.ksh:  

4) Copy letkf executable to this working directory  
# Create input.nml and define nslots=4, and nbslot=4 in params_letkf_nml  
# Also give nbv=20 in params_letkf_nml for number of ensemble members  
cp letkf_XXX.x  EXPERIMENT_WORK_DIRECTORY/  

5) Check output:
# A) compare gs04001.cice5_model.res.nc with anal001.cice5_model.res.nc
# (Should be different)
# B) Difference should be the analysis increment