All of the code specific to the model is stored in the directory "src/model_specific". To implement a new model, create a new directory in src/model_specific using the name of the model you want to add. Copy a set of files to use as a template, e.g. from the mom6 directory.  

These files perform basic interfaces with the numerical model:  
common_\<modelname\>.f90 :: contains all of the I/O for interfacing with the model restart and history/diagnostic files  
common_obs_\<modelname\>.f90 :: contains all of the model-specific logic used to apply the observation operator, as well as observation I/O  
model_params.f90 :: contains the parameters like model prognostic variables, restart file naming convention, etc. You will have to update this to fit your default experiment scenario.    
model_vars.f90 :: contains variables for defining model grid and other static parameters.  This may need to be updated if you are not using an ocean-like model  
input_nml_\<modelname\>.f90 :: this should not need to be updated, but is available in case new input parameters are needed  
common_mpi_\<modelname\>.f90 :: this contains the logic for parallelizing the execution of letkf with this model. This does not need to be changed, but may be updated if you would like to modify the parallelization strategy or if you want to eliminate some variables that are not needed in your model (this will most likely only be in the "set_common_mpi_oceanmodel" routine).  
gdas_diagfile_io.f90 :: this is a work in progress, no need to use this file  

Other model-specific files can be added as needed as long as they are encapsulated to interface only via the files in this directory.  

 
