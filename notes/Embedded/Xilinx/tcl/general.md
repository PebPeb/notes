# General Vivado Tcl

## Fetching information about specific part

``` tcl
report_property [get_property PART [current_project]]
report_property [get_parts <part_name>]
get_lib_cells *
report_utilization
```



Reports the speed of the component

```
report_property -all [lindex [get_speed_models -of [get_bels SLICE_X0Y0/A6LUT]] 0]
```