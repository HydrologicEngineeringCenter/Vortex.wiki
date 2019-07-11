The Vortex API is written in java allowing access via jython scripting. The following example demonstrates importing a grib file via jython script.

This batch script example uses two scripting files:
1. A *.py file that contains the scripting logic
2. A *.bat file that sets the environment and executes the python script

In addition to the script files, two jars were used:
1. A version of the [vortex-all](https://github.com/HydrologicEngineeringCenter/Vortex/releases) jar
2. A version of the [jython-standalone](https://repo1.maven.org/maven2/org/python/jython-standalone/2.7.1/) jar

For reference, the two script files were placed in a "scripts" folder within the vortex distribution root directory.

The python script *met_data_import.py* imports a grib file to a dss by interacting with the Vortex API:
```python
from mil.army.usace.hec.vortex.io import MetDataImport
from mil.army.usace.hec.vortex import Options
from mil.army.usace.hec.vortex.geo import WktFactory
from java.nio.file import Paths

in_files = [Paths.get('C:/Temp/MRMS_GaugeCorr_QPE_01H_00.00_20170102-120000.grib2')]

variables = ['GaugeCorrQPE01H_altitude_above_msl']

clip_shp = 'C:/Temp/Truckee_River_Watershed_5mi_buffer.shp'

geo_options = Options.create()
geo_options.add('pathToShp', clip_shp);
geo_options.add('targetCellSize', '2000');
geo_options.add('targetWkt', WktFactory.shg());

destination = Paths.get('C:/Temp/myPythonImport.dss')

write_options = Options.create()
write_options.add('partF', 'my script import')

myImport = MetDataImport.builder() \
						.inFiles(in_files) \
						.variables(variables) \
						.geoOptions(geo_options) \
						.destination(destination) \
						.writeOptions(write_options) \
						.build()

myImport.process()
```
The batch script *met_data_import.bat* sets the environment and executes the script:

```bat
set "PATH=%CD%\..\bin\gdal-2-4-0\bin;%PATH%"
set "GDAL_DRIVER_PATH=%CD%\..\bin\gdal-2-4-0\bin\gdal\plugins"
set "GDAL_DATA=%CD%\..\bin\gdal-2-4-0\bin\gdal-data"
set "PROJ_LIB=%CD%\..\bin\gdal-2-4-0\bin\proj\SHARE"
java -Dpython.path="C:\libs\java\vortex-all-0.7.2.jar" -Djava.library.path=%CD%\..\bin;%CD%\..\bin\gdal-2-4-0\bin\gdal\java -jar C:\libs\java\jython-standalone-2.7.1.jar met_data_import.py 
```

That's all there is to it. Happy scripting!