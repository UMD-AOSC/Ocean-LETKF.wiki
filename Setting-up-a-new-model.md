All of the code specific to the model is stored in the directory "src/model_specific". To implement a new model, create a new directory in src/model_specific using the name of the model you want to add. Copy a set of files to use as a template, e.g. from the mom6 directory.  

These files perform basic interfaces with the numerical model:  
common_\<modelname\>.f90 :: contains all of the I/O for interfacing with the model restart and history/diagnostic files  
common_obs_\<modelname\>.f90 :: contains all of the model-specific logic used to apply the observation operator, as well as observation I/O  
model_params.f90 :: contains the parameters like model prognostic variables, restart file naming convention, etc.
model_vars.f90 :: contains important variables 