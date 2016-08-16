Please, see the detailed comments below. Thanks to Olivier Lemoine for sharing the example.

```python
from rpn.rpn import RPN
from rpn import level_kinds
from datetime import datetime

path = "path to your file name"
# Open the rpn file for reading
r = RPN(path)

## get list var names
print(r.get_list_of_varnames())


# set the selection criteria
dv = datetime(2008, 4, 5, 17, 0, 0)
do = datetime(2008, 4, 4, 0, 0, 0)
level = 1000.0
varname = "RQ"

# get the field matching the selection criteria above
# note: the returned object is a 2D numpy array
field1 = r.get_record_for_date_and_level(var_name=varname, date=dv, date_o=do, level=level, level_kind=level_kinds.PRESSURE)

print(field1.min(), field1.max())
r.close()

```