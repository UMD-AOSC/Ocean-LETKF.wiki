

## Initialize MOM6 T/S using the CMEMS ocean reanalysis
Cheng Da (cda@umd.edu)

We use the [CMEMS Global Ocean Ensemble Reanalysis]( https://data.marine.copernicus.eu/product/GLOBAL_MULTIYEAR_PHY_ENS_001_031/description) to initialize MOM6 T/S profile. This dataset provides 0.25 deg, 75-level ocean reanalysis from several centers covering 80S to 90N, from 31 Dec 1992 to 30 Dec 2023. The analyzed variables include T/S/ssh/sea ice concentration and thickness. 

Since there is no data between 90S and 80S in this reanalysis, we need to flood the whole domain to fill this part.

### Procedure
1. Download daily/monthly data set from [here](https://data.marine.copernicus.eu/product/GLOBAL_MULTIYEAR_PHY_ENS_001_031/description).
2. Copy the script `convert_cmems.py` to your directory on Discover
	```
	cp /discover/nobackup/cda/swap/forDoruk/m6TS_from_cmems/convert_cmems.py [your_directory]/
	```
	This script creates the T/S field usable by MOM6 by using the CMEMS reanalysis. Its usage can be checked by running `convert_cmems.py --help`  
	```
		usage: convert_cmems.py [-h] --fnin FNIN --oname ONAME [--npes NPES] fnout
		
		convert CMEMS ocean analysis to a file to initialize T/S for MOM6
		
		positional arguments:
		  fnout          output T/S file to initialize MOM6
		
		options:
		  -h, --help     show this help message and exit
		  --fnin FNIN    input cmems file name
		  --oname ONAME  ocean analysis to use (oras, glor, cglo)
		  --npes NPES    num of procceses for parallel-processing
	```
3. For example, we can generate the file `oras_out.nc` using the ORAS5 reanalysis inside the CMEMS dataset, using 64 processes if on the Discover Milan node:
	```
	./convert_cmems.py oras_out.nc --fnin cmems_mod_glo_phy-all_my_0.25deg_P1D-m-20230101.nc --oname oras --npes 64
	```
	It takes ~1.5 min to finish this process. `oras_out.nc` includes variables `temp`, `salt` and geo info.  
4. For the GEOS-ESM run, modify `MOM_input` or `MOM_override` to use `oras_out.nc`. 

### One Test Case
1. Copy the test case on Discover to your directory
	```
	cp -r /discover/nobackup/cda/swap/forDoruk/m6TS_from_cmems .
	```
2. On a Discover Milan node, run the following to generate the output `oras_out64.nc`
	```
	module load python/GEOSpyD/Min24.4.0-0_py3.11
	./convert_cmems.py oras_out64.nc --fnin cmems_mod_glo_phy-all_my_0.25deg_P1D-m-20230101.nc --oname oras --npes 64
	```
3. A sample output `oras_DISCOVER.nc` is provided as a reference here. You can use `compare.py` to check the difference.
4. Some additional diagnostics:
	1. `check_GEOSgcm5deg_ICcmems.ipynb` compares the T, S from this prepared file, and the IC dumped by GEOS-MOM6 for a 5-deg run.
	2. `check_GEOSgcm5deg_Fcst9_from_ICcmems.ipynb` shows the 9-hour forecasts initialized from the user prepared file, for a 5-deg GEOS-MOM6 run.
	3. `oceanAnalysisEnsemble.ipynb` compares the different ocean reanalyses from a sample CMEMS dataset.