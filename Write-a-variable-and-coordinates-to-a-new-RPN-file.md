This example reads a field and corresponding coordinates from an RPN file and writes them into a new RPN file. The example is a courtesy of Richard Harvey.



```python

#
# Author: Richard Harvey
# Date  : 8 September 2016

from rpn.rpn import RPN
from rpn import level_kinds
import numpy as np

PATH = "./"
# open the source file
r = RPN(PATH + "input_file.rpn")
# Read land-use fields
vf = r.get_2D_field_on_all_levels(name='VF')

# Get the rpn info corresponding to the VF fields (the info is used during write, to another rpn file)
field_info = r.get_current_info()

# Get the coordinates labeled with GRDZ
rlon = r.get_first_record_for_name(">>", label="GRDZ")
rlat = r.get_first_record_for_name("^^", label="GRDZ")
# Get the rpn info of the coordinates records (the info is used during write, to another rpn file)
coord_info = r.get_current_info()


#---------------------------------------------------------------------------------------------------
#
# Write out the fields

# First, open the output file

outFILE = RPN(PATH + "TEST.fst", mode='w')

#  write say field "fcan" to outFILE (with the **same** grid parameters as was read from the input file

# write the first level
outFILE.write_2D_field(name="FCAN", level=4, dateo=field_info["dateo"],
                       data=vf[4], ip=None,
                       ig=field_info["ig"],
                       label=field_info["label"], 
                       grid_type=field_info["grid_type"], typ_var=field_info["var_type"],
                       nbits=-field_info["nbits"], data_type=field_info["data_type"])

rlon.shape = (rlon.shape[0], 1)
outFILE.write_2D_field(name=">>",
                       data=rlon, ip=coord_info["ip"],
                       ig=coord_info["ig"],
                       label=coord_info["label"], 
                       grid_type=coord_info["grid_type"], typ_var=coord_info["var_type"],
                       nbits=-coord_info["nbits"], data_type=coord_info["data_type"])


rlat.shape = (1, rlat.shape[0])
outFILE.write_2D_field(name="^^",
                       data=rlat, ip=coord_info["ip"],
                       ig=coord_info["ig"],
                       label=coord_info["label"], 
                       grid_type=coord_info["grid_type"], typ_var=coord_info["var_type"],
                       nbits=-coord_info["nbits"], data_type=coord_info["data_type"])

outFILE.close() 
r.close()
#
#
#---------------------------------------------------------------------------------------------------

```

TODO:
--------

It would be nice to atomatically save the rpn info as a field of the numpy array object, to then use a cleaner write interface. 