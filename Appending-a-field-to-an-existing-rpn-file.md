*NOTE* that you need at least version 0.0.28 of the library to make the following code work for you.

This is an example of how you could quickly append some fields using the library to an existing rpn file. Basically this example converts rotated latlon coordinates (aka tic-tacs) into 2d fields LAT and LON and saves them into the file.
This example also features a better way of opening rpn files using 'with' construct, so you are not required to write r.close() after you are done with the file.

```python


import sys

from rpn.rpn import RPN


def main():
    if len(sys.argv) == 1:
        path = "/RESCUE/skynet3_rech1/huziy/NEI_geophysics/misc_fields/gridcell_areas/test.rpn"
    else:
        path = sys.argv[1]

    with RPN(path, mode="a") as r:
        assert isinstance(r, RPN)

        # ignore coordinate records
        vname = [v for v in r.get_list_of_varnames() if v not in [">>", "^^", "HY"]][0]

        # get any field just to get the metadata and coord indicators
        field = r.get_first_record_for_name(vname)

        lons, lats = r.get_longitudes_and_latitudes_for_the_last_read_rec()



        info = r.get_current_info()

        print(info)

        info["varname"] = "LON"
        r.write_2d_field_clean(lons, properties=info)

        info["varname"] = "LAT"
        r.write_2d_field_clean(lons, properties=info)



    print(sys.argv)
    pass


if __name__ == '__main__':
    main()
```