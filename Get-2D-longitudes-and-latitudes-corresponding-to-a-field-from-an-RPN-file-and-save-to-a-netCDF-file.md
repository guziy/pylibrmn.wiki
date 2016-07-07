Please, see the comments in the code for details. Thanks to Arman Ganji for sharing the example.

```python
# Import the RPN class
from rpn.rpn import RPN

path="newtest.rpn" # input RPN file

r = RPN(path)     # open the RPN file

print(r.get_list_of_varnames()) # get list of variable names inside the file

af = r.get_first_record_for_name(varname="AF")   # read a first field with name 'AF'

print(dir(r)) # Check what else the r object has to offer

# Extract the 2D longitudes and latitudes corresponding to the AF field
lons2d, lats2d = r.get_longitudes_and_latitudes_for_the_last_read_rec() 

# Save the data to the netCDF file
from netCDF4 import Dataset

with Dataset(path + ".nc", "w") as ds:
        ds.createDimension("x", lons2d.shape[0])
        ds.createDimension("y", lons2d.shape[1])

        lon = ds.createVariable("lon", "f4", ("x", "y"))
        lat = ds.createVariable("lat", "f4", ("x", "y"))

        lon[:] = lons2d
        lat[:] = lats2d

```
