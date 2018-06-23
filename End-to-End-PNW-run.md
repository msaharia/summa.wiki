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
* unset LD_LIBRARY_PATH (If you see an error in Cheyenne)
```
```
Install netcdf4
		- conda config --add channels conda-forge 
		- conda install netcdf4
```

* Run `ms configfile -v -n 4`

### Spin-up run
* Forcing: `/glade/p/work/manab/fcast/MetSim/PNW/ensforcing20102016/ens_forc.PNW.GF.2010-2016.001.nc`
* Config: `/glade/p/work/manab/fcast/MetSim/PNW/config/PNW_spinup_20100601_20161231_3H.conf`
* 90 days spin-up from the same file
* Output: `/glade/p/work/manab/fcast/MetSim/PNW/spinupforcing/20100601_20161231_3H`
* Submit spin-up run: `/glade/p/work/manab/fcast/MetSim/PNW/metsimpbs.sh`

### Modify the MetSim output for SUMMA (Change names and convert units)
* `/glade/p/work/manab/fcast/MetSim/PNW/modifyspinupforcing_3H.py`

* Convert dimension name, units etc. to what is required by SUMMA using this script: `/MetSim4SUMMA.py /glade/p/work/manab/SHARP/MetSim/PNW/output/spinup/20170101_20171127/spinup_total.nc`

## Retro run (2010-2016)
* Put `ens_forc.PNW.GF.2010-2016.001.nc` in `MetSim/PNW/input/retro`
* Prepare config file
* Point output to `MetSim/PNW/output/retro`
* 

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
* Edit the time period in the decisions file: `summa_zDecisions_PNW.txt`
* Insert the filename produced by MetSim in this file: `summa_zForcingFileList`
* Give it an Initia 

# MizuRoute
* `git clone https://github.com/nmizukami/mizuRoute.git`
* build the `feature/generic_ncread` branch
* Put the Network topology file for PNW in `route/ancillary_data`: `Network_Topology_Region17_2016_03_21_mod.nc`
* Create a control file by using `


# Plotting
* Start an iPython notebook for R:
  * `qinteractive -l select=1:ncpus=36:mpiprocs=36`
  * `module load python`
  * `module load spyder`
  * `start-notebook`
  * kill past jobs for ports:  `lsof -ti:8888 | xargs kill -9`
  * Follow `ssh` instructions on desktop