The Vortex API is written in java, so anything the wizards do can be driven from a jython script. This guide works through the operations you are most likely to want, then covers the environment each of them needs.

Every example uses two files:
1. A *.py file that contains the scripting logic — *met_data_import.py* and the rest below
2. A launcher that sets the environment and runs it — *RunScript.bat* on Windows, *RunScript.sh* on Linux and macOS

And two downloads:
1. A version of [vortex](https://github.com/HydrologicEngineeringCenter/Vortex/releases)
2. A version of [jython](https://www.jython.org/download.html)

All of the examples below can be found on [github](https://github.com/HydrologicEngineeringCenter/Vortex/tree/master/examples/src/main/jython).

If you have not scripted against Vortex before, start with [Setting up the environment](#setting-up-the-environment) at the end of this guide — none of the examples will run until that is in place.

# Importing gridded data

*met_data_import.py* imports a grib file to a dss:

```python
from mil.army.usace.hec.vortex.io import BatchImporter
from mil.army.usace.hec.vortex.geo import WktFactory

in_files = ['C:/Temp/MRMS_GaugeCorr_QPE_01H_00.00_20170102-120000.grib2']

variables = ['GaugeCorrQPE01H_altitude_above_msl']

clip_shp = 'C:/Temp/Truckee_River_Watershed_5mi_buffer.shp'

geo_options = {
    'pathToShp': clip_shp,
    'targetCellSize': '2000',
    'targetWkt': WktFactory.shg(),
    'resamplingMethod': 'Bilinear'
}

destination = 'C:/Temp/myPythonImport.dss'

write_options = {'partF': 'my script import'}

myImport = BatchImporter.builder() \
    .inFiles(in_files) \
    .variables(variables) \
    .geoOptions(geo_options) \
    .destination(destination) \
    .writeOptions(write_options) \
    .build()

myImport.process()
```

# Clipping to a watershed

*my_batch_clip.py* clips every record in a dss file to the extent of a shapefile. The internal API calls this subsetting rather than clipping, because the perimeter raster cell size is maintained during the operation.

```python
from mil.army.usace.hec.vortex.geo import BatchSubsetter

path_to_input = 'C:/Temp/truckee_2016.dss'

clip_ds = 'C:/Temp/Truckee_River_Watershed_5mi_buffer.shp'

destination = 'C:/Temp/truckee_2016_clipped.dss'

write_options = {'partF': 'clipped'}

myClip = BatchSubsetter.builder() \
    .pathToInput(path_to_input) \
    .selectAllVariables() \
    .setEnvelopeDataSource(clip_ds) \
    .destination(destination) \
    .writeOptions(write_options) \
    .build()

myClip.process()
```

# Applying a constant

*my_batch_calculation.py* multiplies every record in a dss file by a constant. `BatchCalculator` also offers `addValue`, `subtractValue` and `divideValue`; use only one of them per calculation.

```python
from mil.army.usace.hec.vortex.math import BatchCalculator

path_to_input = 'C:/Temp/truckee_2016.dss'

destination = 'C:/Temp/truckee_2016_x2.dss'

write_options = {'partF': 'multiplied by 2'}

myCalculator = BatchCalculator.builder() \
    .pathToInput(path_to_input) \
    .selectAllVariables() \
    .multiplyValue(2.0) \
    .destination(destination) \
    .writeOptions(write_options) \
    .build()

myCalculator.process()
```

# Normalizing against a second dataset

*normalize.py* rescales a set of source grids against a set of normals — bias-correcting QPE against PRISM, for instance — over a given period and interval.

```python
from mil.army.usace.hec.vortex.math import Normalizer
from mil.army.usace.hec.vortex.io import DataReader

from java.time import ZonedDateTime
from java.time import LocalDateTime
from java.time import ZoneId
from java.time import Duration

source = "C:/Temp/qpe.dss"
normals = "C:/Temp/prism.dss"

sourceGrids = DataReader.getVariables(source)
normalGrids = DataReader.getVariables(normals)

start = ZonedDateTime.of(LocalDateTime.of(2017, 1, 1, 0, 0), ZoneId.of("UTC"))
end = ZonedDateTime.of(LocalDateTime.of(2017, 1, 3, 0, 0), ZoneId.of("UTC"))
interval = Duration.ofDays(1)

destination = 'C:/Temp/normalized.dss'

options = {'partF': 'my normalized grids'}

normalizer = Normalizer.builder() \
    .startTime(start) \
    .endTime(end) \
    .interval(interval) \
    .pathToSource(source) \
    .sourceVariables(sourceGrids) \
    .pathToNormals(normals) \
    .normalsVariables(normalGrids) \
    .destination(destination) \
    .writeOptions(options) \
    .build()

normalizer.normalize()
```

# Masking values below a threshold

*filter_no_data.py* masks every grid cell below zero, writing each input to a new dss file alongside it. This one loops over a directory, so it is worth running with a larger heap.

```python
from mil.army.usace.hec.vortex.math import BatchSanitizer
from mil.army.usace.hec.vortex import Options
from glob import glob

d_files = glob(r"G:\UA\*.dss")

for dss_file in d_files:

    basin = 'MISSOURI RIVER BASIN'
    ds = 'UA_sanitized'

    output_dss = dss_file[:-4] + '_noData.dss'
    write_options = Options.create()
    write_options.add('partF', ds)
    write_options.add('partA', 'SHG')
    write_options.add('partB', basin)
    mySanitizer = BatchSanitizer.builder()\
            .pathToInput(dss_file)\
            .selectAllVariables()\
            .minimumThreshold(-0.1)\
            .destination(output_dss)\
            .writeOptions(write_options).build()
    mySanitizer.process()
```

# Converting grids to a time series

*grid_to_point_Converter.py* derives a zonal statistic time series from gridded records, using a shapefile attribute to name each zone. Like the previous example it loops over a directory and benefits from a larger heap.

```python
from mil.army.usace.hec.vortex.convert import GridToPointConverter
from mil.army.usace.hec.vortex import Options
from mil.army.usace.hec.vortex.io import DataReader
from glob import glob
from java.nio.file import Paths

#DSS Grid Files to convert to time series
d_files = glob(r"G:\UA\*_noData.dss")

#Output DSS File
output_dss = Paths.get(r"G:\UA\ts\UA_SWE_Depth_MoRiverBasin.dss")

#Shapefile
clip_shp = Paths.get(r"C:\workspace\Mo River\shp\MissouriRiverBasin_alb.shp")

#Shapefile attribute for zonal statistics
name = 'NAME'

#Output DSS file path partA
basin = 'MISSOURI RIVER BASIN'
ds = 'UA_sanitized'

#Loop through each dss file
for dss_file in d_files:

    #Get dss pathnames
    sourceGrids = DataReader.getVariables(dss_file)

    #Output DSS write options
    write_options = Options.create()
    write_options.add('partF', ds)
    write_options.add('partA', 'SHG')
    write_options.add('partB', basin)

    #Convert the Data
    myConverter = GridToPointConverter.builder()\
            .pathToGrids(dss_file)\
            .variables(sourceGrids)\
            .pathToFeatures(clip_shp)\
            .field(name)\
            .destination(output_dss)\
            .writeOptions(write_options).build()
    myConverter.convert()
```

# Setting up the environment

The python is the same for every version of Vortex. The launcher is not: the layout of the distribution changed in v1.0.0, so use the one that matches your install. Substitute the name of your script for `<script>.py`, and run it from the directory the script is in.

On Linux and macOS, make the launcher executable before running it — `chmod +x RunScript.sh`, then `./RunScript.sh`. On Windows, double-click *RunScript.bat* or run it from a command prompt.

## v1.0.0 and later — Windows

*RunScript.bat*

```bat
set "VORTEX_HOME=C:\Programs\vortex-1.0.0"
set "PATH=%VORTEX_HOME%\app;%VORTEX_HOME%\app\gdal;%VORTEX_HOME%\app\netcdf;%PATH%"
set "CLASSPATH=%VORTEX_HOME%\app\*"
C:\Programs\jython2.7.2\bin\jython.exe -J-Xmx2g ^
  -Djava.library.path=%VORTEX_HOME%\app;%VORTEX_HOME%\app\gdal ^
  -Dvortex.gdal.data=%VORTEX_HOME%\app\gdal\gdal-data ^
  -Dvortex.proj.lib=%VORTEX_HOME%\app\gdal\projlib ^
  <script>.py
```

## v1.0.0 and later — Linux

*RunScript.sh*

```sh
#!/bin/sh
export APPDIR=/opt/vortex-1.0.0/lib/app
export CLASSPATH="$APPDIR/*"
/opt/jython2.7.2/bin/jython -J-Xmx2g \
  -Djava.library.path="$APPDIR:$APPDIR/gdal:/usr/lib/jni" \
  -Dvortex.gdal.data="$APPDIR/gdal/gdal-data" \
  -Dvortex.proj.lib="$APPDIR/gdal/proj" \
  <script>.py
```

## v1.0.0 and later — macOS

*RunScript.sh*

```sh
#!/bin/sh
export APPDIR=/Applications/vortex-ui.app/Contents/app
export CLASSPATH="$APPDIR/*"
/opt/jython2.7.2/bin/jython -J-Xmx2g \
  -Djava.library.path="$APPDIR:$APPDIR/gdal" \
  -Dvortex.gdal.data="$APPDIR/gdal-data" \
  -Dvortex.proj.lib="$APPDIR/proj-db" \
  <script>.py
```

Three things differ between the platforms and are easy to get wrong:

The GDAL data and PROJ database sit in different places. Windows and Linux carry both inside the GDAL bundle, but Linux names the PROJ directory `proj` where Windows names it `projlib`; macOS ships them as separate artifacts that land beside `gdal` rather than inside it. The values above are the ones the wizards themselves use.

Only Windows needs `PATH` set. Its DLLs resolve through the OS search path, so `app`, `app\gdal` and `app\netcdf` all have to be on it. The Linux libraries carry `$ORIGIN` in their own search path and the macOS libraries reference their siblings through `@loader_path`, so on both, `java.library.path` alone resolves everything and no `LD_LIBRARY_PATH` or `DYLD_LIBRARY_PATH` is wanted. On Linux, setting `LD_LIBRARY_PATH` is actively risky: it takes precedence over the default search path rather than acting as a fallback.

`$APPDIR` is where jpackage puts the jars and natives, and its location depends on the platform: `app` under the install directory on Windows, `lib/app` on Linux, and `Contents/app` inside the `.app` bundle on macOS. If a path above does not match your install, find it with `ls "$APPDIR"` — you are in the right place when you can see `gdal` and a few dozen jars.

The macOS path carries no version, because the disk image installs the bundle as `vortex-ui.app`. If you keep more than one release by renaming bundles, point `APPDIR` at the one you mean; if you run the application from somewhere other than Applications, substitute that location.

v0.14.1 was the last release with the old layout: the jars in `lib`, the natives in `bin`, and `GDAL_DATA` and `PROJ_LIB` as environment variables rather than system properties.

## Before v1.0.0 — Windows

*RunScript.bat*

```bat
set "VORTEX_HOME=C:\Programs\vortex-0.14.1"
set "PATH=%VORTEX_HOME%\bin;%VORTEX_HOME%\bin\gdal;%VORTEX_HOME%\bin\netcdf;%PATH%"
set "GDAL_DATA=%VORTEX_HOME%\bin\gdal\gdal-data"
set "PROJ_LIB=%VORTEX_HOME%\bin\gdal\projlib"
set "CLASSPATH=%VORTEX_HOME%\lib\*"
C:\Programs\jython2.7.2\bin\jython.exe -J-Xmx2g ^
  -Djava.library.path=%VORTEX_HOME%\bin;%VORTEX_HOME%\bin\gdal;%VORTEX_HOME%\bin\hdf ^
  <script>.py
```

## Before v1.0.0 — Linux

*RunScript.sh*

```sh
#!/bin/sh
export VORTEX_HOME=/opt/vortex-0.14.1
export GDAL_DATA="$VORTEX_HOME/bin/gdal/gdal-data"
export PROJ_LIB="$VORTEX_HOME/bin/gdal/proj"
export CLASSPATH="$VORTEX_HOME/lib/*"
/opt/jython2.7.2/bin/jython -J-Xmx2g \
  -Djava.library.path="$VORTEX_HOME/bin:$VORTEX_HOME/bin/gdal:/usr/lib/jni" \
  <script>.py
```

## Before v1.0.0 — macOS

*RunScript.sh*

```sh
#!/bin/sh
export VORTEX_HOME=/Applications/vortex-0.14.1
export GDAL_DATA="$VORTEX_HOME/bin/gdal-data"
export PROJ_LIB="$VORTEX_HOME/bin/proj-db"
export CLASSPATH="$VORTEX_HOME/lib/*"
/opt/jython2.7.2/bin/jython -J-Xmx2g \
  -Djava.library.path="$VORTEX_HOME/bin:$VORTEX_HOME/bin/gdal:$VORTEX_HOME/bin/hdf" \
  <script>.py
```

`bin` itself is on the library path on all three, not just its subdirectories: heclib extracts straight into it rather than into a directory of its own. The same is true of HDF on Linux, where `libjhdf5.so` lands in `bin`, while Windows and macOS put it in `bin/hdf`.

Raise `-J-Xmx` if you are working through a large set of files; the two examples above that loop over a directory use `-J-Xmx10g`. On Windows, adding `cmd /k` on a line of its own keeps the window open afterwards, which is useful while you are still getting a script to run.

# What changed in v1.0.0

The wizards are now built with `jpackage`, which changed how a release is laid out:

| Before | From v1.0.0 |
| --- | --- |
| `lib\` — the jars | `app\` — the jars |
| `bin\` — javaHeclib | `app\` — javaHeclib |
| `bin\gdal\` | `app\gdal\` |
| `jre\` — a full JRE | `runtime\` — a trimmed runtime, no `java` launcher |

Three differences matter to a script:

`GDAL_DATA` and `PROJ_LIB` are replaced by the `vortex.gdal.data` and `vortex.proj.lib` system properties. A `jpackage` launcher cannot set environment variables, so Vortex reads these properties instead and applies them to GDAL itself. The environment variables still work, since GDAL reads them directly when the properties are absent, but the properties are what Vortex looks at and they take precedence.

`PATH` still has to be set by hand, and now needs `app\netcdf` as well. The wizards get away without setting it because they correct their own `PATH` at startup; a script calls the API directly and never goes through that, so it has to arrange its own.

`jython.exe` finds its own java, so these examples need no change on that account. If you have `JAVA_HOME` pointed at `%VORTEX_HOME%\jre` from an earlier release, repoint it: that directory is gone, and the `runtime\` replacing it has no `java` launcher.

That is all there is to it. Happy scripting!
