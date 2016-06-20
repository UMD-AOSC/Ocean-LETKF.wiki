This is the main program.  

The process is as follows:  

1) Open and read namelist files for program specifications, or to change default parameter values
2) Initialize modules that require initialization  
3) Allocate memory for main data storage arrays  
4) Read forecast ensemble  
5) Write ensemble mean and spread (for plotting)  
6) Call main assimilation routine (das_letkf, in letkf_tools.f90)  
7) Write analysis ensemble (initial conditions for next forecast)  
8) Write analysis mean and spread (for plotting)  
