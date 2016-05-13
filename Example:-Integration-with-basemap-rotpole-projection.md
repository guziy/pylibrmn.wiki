Here is a cool way to generate basemap object for plotting geographic fields for the rotated pole projection stored in rpn files:

```python
from rpn.rpn import RPN
from rpn.domains.rotated_lat_lon import RotatedLatLon

#open the rpn file
r = RPN(path)
   
#read a field 
data = r.get_first_record_for_name(vname)
   
#get longitudes and latitudes fields
lons2d, lats2d = r.get_longitudes_and_latitudes_for_the_last_read_rec()
   
#get projection parameters
params = r.get_proj_parameters_for_the_last_read_rec()
   
#create projection object
rll = RotatedLatLon(**params)

#Get the basemap object for the projection and domain defined by the coordinates
b = rll.get_basemap_object_for_lons_lats(lons2d, lats2d)
x, y = b(lons2d, lats2d)
b.drawcoastlines()
img = b.pcolormesh(x, y, data)
b.colorbar(img)
```


You can find [here](https://github.com/guziy/pylibrmn/blob/master/src/rpn/tests/test_basemap_integration.py) a working example in the form of a nose test..