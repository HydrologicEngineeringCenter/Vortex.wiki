Welcome to the Vortex wiki!

Vortex is a collection of data processing utilities targeted for Hydrologic Engineering Center applications, e.g. HEC-HMS. The Vortex API uses [NetCDF Java](https://www.unidata.ucar.edu/software/thredds/current/netcdf-java/) and [GDAL](https://gdal.org/) libraries to perform operations on spatial data.

Each utility is available as a wizard in the Vortex user interface, and everything the wizards do can also be driven from a script — see the [Jython Scripting Guide](Jython-Scripting-Guide).

To get started, download a release and unpack it: see [Installation](Installation).

# The utilities

## Getting data in and out

The **importer** utility takes NetCDF, Grib, HDF, ASC, or HEC-DSS files as input, gives the user options for clipping, re-projecting, and resampling data, and writes to HEC-DSS format.

The **grid-to-point-converter** utility converts gridded data to basin-average time-series data.

The **image-exporter** utility writes grids out as image files.

## Changing extent and resolution

The **clipper** utility clips grids to a shapefile or a bounding envelope.

The **time-step-resampler** utility resamples a set of grids to a different time step.

## Changing values

The **calculator** utility applies a constant to every grid in a set, by addition, subtraction, multiplication or division.

The **normalizer** utility normalizes volumes from one set of grids to another, e.g. normalize hourly QPE grids to daily [PRISM](http://www.prism.oregonstate.edu/) grids.

The **sanitizer** utility masks values falling outside a minimum or maximum threshold.

The **gap-filler** utility fills gaps in a set of grids, by linear interpolation or by focal mean.

## Changing time

The **time-shifter** utility shifts grids in time.

# Reference

[Installation](Installation) — downloading and unpacking a release on Windows, Linux and macOS, for v0.15.0 and later and for earlier releases.

[Jython Scripting Guide](Jython-Scripting-Guide) — setting up the environment and worked examples for the operations above, on Windows, Linux and macOS.

[Batch Import Options](Batch-Import-Options) — the geoprocessing and write options accepted by the importer, including clipping, reprojection, resampling and DSS pathname parts.

[Raster Filename Parsing](Raster-Filename-Parsing) — how Vortex reads dates, variable types and units out of filenames for formats that do not describe themselves, such as GeoTIFF and ASC.

[NetCDF requirements](NetCDF-requirements) — what Vortex expects of a NetCDF file, and what to do about one that lacks a `time_bnds` variable.
