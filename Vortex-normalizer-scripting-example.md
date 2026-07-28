The Vortex API is written in java allowing access via jython scripting. The following example demonstrates normalizing a set of grids via jython script.

This batch script example uses two scripting files:
1. A *.py file that contains the scripting logic
2. A *.bat file that sets the environment and executes the python script

In addition to the script files, two jars were used:
1. A version of [vortex](https://github.com/HydrologicEngineeringCenter/Vortex/releases)
2. A version of [jython](https://www.jython.org/download.html)

The python script *normalize.py* rescales a set of source grids against a set of normals, writing the result to a dss, by interacting with the Vortex API:
```python
from mil.army.usace.hec.vortex.math import Normalizer
from mil.army.usace.hec.vortex.io import DataReader

from java.time import ZonedDateTime
from java.time import LocalDateTime
from java.time import ZoneId
from java.time import Duration

source = 'C:/Temp/qpe.dss'
normals = 'C:/Temp/prism.dss'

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

The python script is the same for every version of Vortex. The batch script is not: the layout of the distribution changed in v0.15.0, so use the one that matches your install.

## v0.15.0 and later

```bat
set "VORTEX_HOME=C:\Programs\vortex-0.15.0"
set "PATH=%VORTEX_HOME%\app;%VORTEX_HOME%\app\gdal;%VORTEX_HOME%\app\netcdf;%PATH%"
set "CLASSPATH=%VORTEX_HOME%\app\*"
C:\Programs\jython2.7.2\bin\jython.exe -J-Xmx2g -Djava.library.path=%VORTEX_HOME%\app;%VORTEX_HOME%\app\gdal -Dvortex.gdal.data=%VORTEX_HOME%\app\gdal\gdal-data -Dvortex.proj.lib=%VORTEX_HOME%\app\gdal\projlib normalize.py
```

## Before v0.15.0

```bat
set "VORTEX_HOME=C:\Programs\vortex-0.10.16"
set "PATH=%VORTEX_HOME%\bin;%VORTEX_HOME%\bin\gdal;%PATH%"
set "GDAL_DATA=%VORTEX_HOME%\bin\gdal\gdal-data"
set "PROJ_LIB=%VORTEX_HOME%\bin\gdal\projlib"
set "CLASSPATH=%VORTEX_HOME%\lib\*"
C:\Programs\jython2.7.2\bin\jython.exe -J-Xmx2g -Djava.library.path=%VORTEX_HOME%\bin;%VORTEX_HOME%\bin\gdal normalize.py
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

`jython.exe` finds its own java, so this example needs no change on that account. If you have `JAVA_HOME` pointed at `%VORTEX_HOME%\jre` from an earlier release, repoint it: that directory is gone, and the `runtime\` replacing it has no `java` launcher.

This example can be found on [github](https://github.com/HydrologicEngineeringCenter/Vortex/tree/master/examples/src/main/jython).

That's all there is to it. Happy scripting!
