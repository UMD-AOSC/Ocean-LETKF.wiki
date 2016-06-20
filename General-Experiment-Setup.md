The data assimilation cycle typically requires a forecast and assimilation step.  Here we break that into 4 parts:  
1) model_prep  
2) model  
3) letkf_prep  
4) letkf  

Optionally, there may also be:  
5) 3DVar recentering (for Hybrid-Gain method)  
6) Data archive step  

These steps are currently run using an xml scripting language and the rocoto workflow manager. In some more detail,  

model_prep (1 job per member): Includes setting up the initial conditions based on the previous cycle's forecast and analysis, setting up the surface forcing files, setting up temperature and salinity relaxation files at the surface.  

model (1 job per member): Run the model. Each member has its own job, so all ensemble members run in parallel.  

letkf_prep (1 job per member): Run the mppnccombine utility to put model subpanels back together into a single file for each member. Compute the "H(x)" for each member, for each timestep, in a separate working directory. Link the model restart forecast files to the letkf working directory as the '1st guess' files. Copy the forecast being updated with new initial conditions as the 'template' analysis output files.  

letkf (1 job): Run the letkf.f90 main program.  

It has been found to be most effective to store each analysis cycle in its own directory with the cycle's date, e.g.  
2007010200/  

Which then contains:  
letkf/  letkf_prep/  model/  model_prep/  

Inside model_prep, model, and letkf_prep are directories for each member, e.g.  
01/  02/  03/  ... 56/  

Inside letkf/ is the set of all working files to run the letkf.x executable.  
