SUBROUTINE set_common_oceanmodel  

Sets up the grid structure for your model.  
Can read in from a file here.  

Provide lon2d, lat2d, lev  
Prvide "kmt" which is depth of grid cells to be assimilated (0 for no assimilation)  
No longer needed: dx, dy  

2 types of input files supported:  
'diagnostic' and 'restart'  
read_diag (input data from diagnostic/history files for computing OMFs)  
read_restart (input data that contains variables to be updated by DA)  
write_restart (output data that has variables that have been updated by DA)  
