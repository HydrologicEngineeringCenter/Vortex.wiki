The Vortex API is written in java allowing access via jython scripting. The following example demonstrates importing a grib file via jython script.

This batch script example uses two scripting files:
1. A *.py file that contains the scripting logic
2. A *.bat file that sets the environment and executes the python script

In addition to the script files, two jars were used:
1. A version of [vortex](https://github.com/HydrologicEngineeringCenter/Vortex/releases)
2. A version of [jython-standalone.jar](https://www.jython.org/download.html)

The python script *met_data_import.py* imports a grib file to a dss by interacting with the Vortex API:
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

The python script is the same for every version of Vortex. The batch script is not: the layout of the distribution changed in v0.15.0, so use the one that matches your install.

## v0.15.0 and later

```bat
set "VORTEX_HOME=C:\Programs\vortex-0.15.0"
set "PATH=%VORTEX_HOME%\app;%VORTEX_HOME%\app\gdal;%VORTEX_HOME%\app\netcdf;%PATH%"
set "CLASSPATH=C:\Programs\jython-standalone-2.7.2.jar;%VORTEX_HOME%\app\*"
"%JAVA_HOME%\bin\java.exe" -Xmx2g -Djava.library.path=%VORTEX_HOME%\app;%VORTEX_HOME%\app\gdal -Dvortex.gdal.data=%VORTEX_HOME%\app\gdal\gdal-data -Dvortex.proj.lib=%VORTEX_HOME%\app\gdal\projlib org.python.util.jython met_data_import.py
```

**You need your own Java.** Earlier releases shipped a full JRE at `%VORTEX_HOME%\jre` that scripts could run. From v0.15.0 the distribution carries a trimmed runtime built for the wizards alone; it has no `java` launcher, so point `JAVA_HOME` at any Java 17 or later install.

## Before v0.15.0

```bat
set "VORTEX_HOME=C:\Programs\vortex-0.11.2"
set "PATH=%VORTEX_HOME%\bin;%VORTEX_HOME%\bin\gdal;%PATH%"
set "GDAL_DATA=%VORTEX_HOME%\bin\gdal\gdal-data"
set "PROJ_LIB=%VORTEX_HOME%\bin\gdal\projlib"
set "CLASSPATH=C:\Programs\jython-standalone-2.7.2.jar;%VORTEX_HOME%\lib\*"
%VORTEX_HOME%\jre\bin\java.exe -Xmx2g -Djava.library.path=%VORTEX_HOME%\bin;%VORTEX_HOME%\bin\gdal org.python.util.jython met_data_import.py
```

## What changed in v0.15.0

The wizards are now built with `jpackage`, which changed how a release is laid out:

| Before | From v0.15.0 |
| --- | --- |
| `lib\` — the jars | `app\` — the jars |
| `bin\` — javaHeclib | `app\` — javaHeclib |
| `bin\gdal\` | `app\gdal\` |
| `jre\` — a full JRE | `runtime\` — a trimmed runtime, no `java` launcher |

Two other differences matter to a script:

`GDAL_DATA` and `PROJ_LIB` are replaced by the `vortex.gdal.data` and `vortex.proj.lib` system properties. A `jpackage` launcher cannot set environment variables, so Vortex reads these properties instead and applies them to GDAL itself. The environment variables still work, since GDAL reads them directly when the properties are absent, but the properties are what Vortex looks at and they take precedence.

`PATH` still has to be set by hand, and now needs `app\netcdf` as well. The wizards get away without setting it because they correct their own `PATH` at startup; a script calls the API directly and never goes through that, so it has to arrange its own.

This example can be found on [github](https://github.com/HydrologicEngineeringCenter/Vortex/tree/master/examples/src/main/jython).

That's all there is to it. Happy scripting!
