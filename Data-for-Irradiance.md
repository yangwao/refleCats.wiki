# Irradiance
The direct, diffuse, and reflected solar radiation that strikes a surface. Usually expressed in kilowatts per square meter. Irradiance multiplied by time equals insolation.

### Global horizontal irradiance
The total amount of shortwave radiation received from above by a horizontal surface. This value is of particular interest to photovoltaic installations and includes both Direct Normal Irradiance (DNI) and Diffuse Horizontal Irradiance (DIF).

### Data from Copernicus

* http://atmosphere.copernicus.eu/catalogue#/product/urn:x-wmo:md:int.ecmwf::copernicus:cams:prod:an:surface-solar-irradiation:pid291
 * The McClear Clear-Sky Irradiation service, available worldwide, delivers time series of irradiation that would be observed at a specific site under clear sky conditions, with a time step ranging from 1 min to 1 month. The Global, Direct and Diffuse Horizontal Irradiation, as well as the Beam Normal Irradiation are provided.
* http://atmosphere.copernicus.eu/catalogue#/product/urn:x-wmo:md:int.ecmwf::copernicus:cams:prod:an:surface-solar-irradiation:pid327
 * The CAMS Radiation service provides time series of Global, Direct, and Diffuse Irradiations on horizontal surface, and Direct Irradiation on normal plane (DNI) for the actual weather conditions as well as for clear-sky conditions. The geographical coverage is the field-of-view of the Meteosat satellite, roughly speaking Europe, Africa, Atlantic Ocean, Middle East (-66? to 66? in both latitudes and longitudes).

### Tips for data sources
* http://www.pvsyst.com/en/publications/meteo-data-sources
* https://github.com/KimberlyMunoz/SolarDatasets/tree/gh-pages/_datasets
* http://www.programmableweb.com/category/solar/api
* http://www.pvsyst.com/en/publications/meteo-data-sources

### API
* https://developer.nrel.gov/docs/solar/

* (US-only) https://developer.nrel.gov/docs/solar/solar-resource-v1/ 
 * This data provides monthly average and annual average daily total solar resource averaged over surface cells of 0.1 degrees in both latitude and longitude, or about 10 km in size. The values returned are kWh/m2/day (kilowatt hours per square meter per day).

* NOAA offers data from 1991 to 2010 from 1500 ground stations in the US, with nominally hourly cadence
 * http://www.ncdc.noaa.gov/data-access/land-based-station-data/land-based-datasets/solar-radiation

* http://solargis.com/products/maps-and-gis-data/free/overview/

* http://opendata.stackexchange.com/questions/1064/api-for-sun-radiation-illuminance-data

* http://en.openei.org/search/#q=irradiance

### SBUV/2
* The SBUV/2 measures solar irradiance and Earth radiance (backscattered solar energy) in the near ultraviolet spectrum (160 to 400 nm). 
* https://wdc.dlr.de/sensors/sbuv/
* https://en.wikipedia.org/wiki/SBUV/2
* https://maps.nrel.gov/nsrdb-viewer/#/?aL=e8KZAu%255Bv%255D%3Dt%268VWYIh%255Bv%255D%3Dt%268VWYIh%255Bd%255D%3D1&bL=groad&cE=0&lR=0&mC=40.21244%2C-91.625976&zL=4