# Grid2Poly tools
* Forcing data for MetSim created by `/home/andywood/proj/overtheloop/scripts/ens_forc/grid2polyhome/andywood/proj/overtheloop/scripts/ens_forc/grid2poly/poly2poly.map_timeseries.py`
* Create a SWE field in `ncap2 -s "swe=prcp*0" INFILE OUTFILE`
* Check if both have same HRU set

# MetSim

This tool is used to downscale data from daily to hourly and create the inputs required for SUMMA.
```
$ git clone https://github.com/UW-Hydro/MetSim.git
$ cd MetSim
$ python setup.py install
$ py.test --verbose
```
```
Install netcdf4
		- conda config --add channels conda-forge 
		- conda install netcdf4
```
* Run `ms configfile -v -n 4`
* Convert dimension name, units etc. to what is required by SUMMA using this script: `modifyspinupforcing_3H.py`

# SUMMA

Variables of interest:
```
pptrate
airtemp
scalarRainPlusMelt
scalarSWE
averageInstantRunoff
scalarTotalSoilWat
hruId
```
* Make on `develop` branch with following config:
* 7 year retro run: `20100601:00:00-20161231:21:00` using `./bin/summa.exe -g 1 50 -r e -m SUMMAFILEMANAGER`
* Create job scripts using: `cheyenne_job_creator.R`


# MizuRoute
# Plotting