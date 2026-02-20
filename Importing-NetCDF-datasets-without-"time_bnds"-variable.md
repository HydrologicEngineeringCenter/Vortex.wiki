If you attempt to import a NetCDF file WITHOUT the `time_bnds` variable you will receive an error message: 

> CF compliance check failed: One or more NetCDF datasests do not contain a "time_bnds" variable. Imported start/end times may be inaccurate. Use the time-shifter utility to shift start and/or end times after import.

<img width="472" height="176" alt="image" src="https://github.com/user-attachments/assets/5c61236d-67c8-46e9-b218-7dd5caf5b134" />

If the NetCDF file doesn't include a [time_bnds](https://cfconventions.org/cf-conventions/cf-conventions.html#bounds-one-d) variable, which defines the interval over which the data applies, Vortex doesn't make any guesses about what that might be. For this case data processing happens in two steps:
1) Use the **importer** utility to import the data to HEC-DSS and 
2) Use the **time-shifter** utility to shift the start time and/or end time of the HEC-DSS grids by some amount, e.g. shift the start time by -1 hours.

**To recap, you must use two utilities for this import: the importer and the time-shifter!** 

For cases where non-CF compliant NetCDF files have been published we recommend contacting the originator of the data and ask them to include a `time_bnds` variable to be more explicit about the data interval.