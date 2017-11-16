# Grid2Poly tools
* Forcing data for MetSim created by `/home/andywood/proj/overtheloop/scripts/ens_forc/grid2polyhome/andywood/proj/overtheloop/scripts/ens_forc/grid2poly/poly2poly.map_timeseries.py`
* Create a SWE field in `ncap2 -s "swe=prcp*0" INFILE OUTFILE`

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



# SUMMA

Variables of interest:
* pptrate
* airtemp
* scalarRainPlusMelt
* scalarSWE
* averageInstantRunoff
* scalarTotalSoilWat
* hruId

# MizuRoute
# Plotting