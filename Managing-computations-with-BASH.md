## About Bash

See the [GNU Bash website ](https://www.gnu.org/software/bash/).

### Why Bash? 

Bash scripting can be an efficient tool in order to manage series of computations for different sets of input parameters, all of that on a distant machine which 99% of the time will run on Linux. 

Bash scripts are plain text files containing sequences of bash commands to be executed by the machine, and thus do not need compiling or any other program than bash.

### What can Bash do?

Plenty of things, among which file automatic filling, complex pre-calculations, managing all this through for and while loops, conditional statements, etc.

### How to use it to manage my computations?

Basically, Bash scripts can be used to automatically generate running directories, put in there all the required input files, and submit the job to e.g. SLURM.

## Example

We'll go through a working example, and detail the meaning of every relevant subpart of the code.

For this example, we consider that we have a Python script, called `generate_input_for_MOM6.py`, that generates a bunch of [NetCDF](https://www.unidata.ucar.edu/software/netcdf/) files to be given as input to (e.g.) MOM6.

This Python script could look like this:

```python
### Import all the required modules
import numpy as np
import xarray as xr

### Generate grid

lat_north=-30.0 ; lon_west=0.0   # Domain boundaries (in degrees north and east)
lat_south=-70.0 ; lon_east=80.0
max_depth=4000.0                 # Maximum depth (in meters)

grid = xr.Dataset()
# Do some complex stuff
grid.to_netcdf('grid.nc')

## Generate synthetic surface forcings

max_wind_stress=0.15 # Maximum surface wind stress (in Pa)
max_heat_flux=20     # Maximum heat flux (in W/m2)

wind_stress = xr.Dataset()
heat_flux = xr.Dataset()
# Do some complex stuff
wind_stress.to_netcdf('wind_stress.nc')
heat_flux.to_netcdf('heat_flux.nc')
```
This Python scripts generates 3 NetCDF files, one containing the full grid data, and the other two containing the surface forcing data.
While the grid specification might not change much from one computation to another, forcing parameters are something that we want to be able to change easily in order to study the response of the model to these changing parameters, and this is where Bash scripts come into play.

The first step is to create a template Python file, say `generate_input_for_MOM6.py.temp` that is exactly the same as the one above, but where numerical values of parameters are replaced by keywords, and which would look like this:

```python
### Import all the required modules
import numpy as np
import xarray as xr

### Generate grid

lat_north=LAT_NORTH ; lon_west=LON_WEST   # Domain boundaries (in degrees north and east)
lat_south=LAT_SOUTH ; lon_east=LON_EAST
max_depth=MAX_DEPTH                 # Maximum depth (in meters)

grid = xr.Dataset()
# Do some complex stuff
grid.to_netcdf('grid.nc')

## Generate synthetic surface forcings

max_wind_stress=MAX_WIND_STRESS # Maximum surface wind stress (in Pa)
max_heat_flux=MAX_HEAT_FLUX     # Maximum heat flux (in W/m2)

wind_stress = xr.Dataset()
heat_flux = xr.Dataset()
# Do some complex stuff
wind_stress.to_netcdf('wind_stress.nc')
heat_flux.to_netcdf('heat_flux.nc')
```
See how e.g. `max_wind_stress=0.15` was replaced by `max_wind_stress=MAX_WIND_STRESS`.
```bash
#!/bin/bash

#########################################
#   DOMAIN DEFINITION (does not change)
#########################################

LAT_NORTH=-30.0
LAT_SOUTH=-70.0
LON_WEST=0.0
LON_EAST=80.0
MAX_DEPTH=4000.0

#########################################
#   FORCING PARAMETERS (do change)
#########################################

for MAX_WIND_STRESS in 0.05 0.10 0.15
do
for MAX_HEAT_FLUX in 10.0 20.0
do

RUNDIR="run_tau=${MAX_WIND_STRESS}_heat=${MAX_HEAT_FLUX}"

mkdir -p $RUNDIR
cd $RUNDIR

TEMPFILE="../generate_input_for_MOM6.py.temp"
IFILE="generate_input_for_MOM6.py"

cat $TEMPFILE \
| sed s/LAT_NORTH/$LAT_NORTH/g \
| sed s/LAT_NORTH/$LAT_NORTH/g \
| sed s/LAT_NORTH/$LAT_NORTH/g \
| sed s/MAX_WIND_STRESS/$MAX_WIND_STRESS/g \
| sed s/MAX_HEAT_FLUX/$MAX_HEAT_FLUX/g  \
> $IFILE

done
done

```
