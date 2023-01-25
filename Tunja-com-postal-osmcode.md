Principais comando usados para acrescentar uma _chave_ com um valor gerado no Postgresql e retornar geojson novamente. Notar as opções para preservar _fid_ e _case_.

Documentação _ogr2ogr_: https://gdal.org/programs/ogr2ogr.html.


```sh
unzip Geojson.zip

sudo docker run --rm --network host -v /tmp/sandbox:/tmp osgeo/gdal ogr2ogr  -overwrite -lco "FID=objectid" -lco GEOMETRY_NAME=geometry -lco LAUNDER=NO -f "PostgreSQL" PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " /tmp/Consolidado_total_rural_2023.geojson 
```

Notar o uso do contexto para usar menos tempo na geração de códigos postais.
```sql
CREATE TABLE consolidado_total_rural_2023_postal AS
SELECT "objectid","COD_MPIO","X_LONG","Y_LAT","direccion_","DIRECC_NOR","Fecha_actu","VEREDA_V1","VEREDA_V2","Criterio_u", ((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code' ) AS osmcode, geometry
FROM "Consolidado_total_rural_2023"
;
```

```sh
sudo docker run --rm --network host -v /tmp/sandbox:/tmp osgeo/gdal ogr2ogr -f "GeoJSON" /tmp/Consolidado_total_rural_2023_con_postal_osmcode.geojson PG:"dbname='dl03t_main' host='localhost' port='5432' user='postgres'" "consolidado_total_rural_2023_postal"

zip -r Geojson_con_postal_code.zip Geojson

```