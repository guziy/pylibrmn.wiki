Here is an example based on a case required by Gemechu F., where he needed to get fields for different time steps and save it into a 3D numpy array with dimensions (time, lon, lat), for convenience. I've tried to make the example clearer by adding comments, hopefully, it'll help someone in the future.


```python
from rpn.rpn import RPN
from rpn import level_kinds
import numpy as np

# a) get your data into memory
file_path = "/gs/project/ugh-612-aa/gemechu/NA_ARCHIVE/NA_class_teb/Samples/NA_class_teb__daily_1985_1990_TJ.rpn"
r = RPN(file_path)
# tt1 is a dictionary {datetime: 2D numpy array},
tt1 = r.get_all_time_records_for_name(varname="TJ")

# get all the keys of the dictionary and sort them
dates = list(sorted(tt1.keys()))

# then pull the field according to the sorted dates from the dictionary 
# and put them in the list, then convert it to the 
# numpy array
tt_3d = np.asarray([tt1[d] for d in dates])

# print the shape of the array
print(tt_3d.shape)

```