
## Primeira versão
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

## Segunda versão

Retornar um shapefile com um atributo adicional com valor calculado pelo PG, a partir de um arquivo json.

Notar alteração no nome do FID.

```sql
DROP TABLE "Consolidado_total_rural_2023" ;
DROP TABLE consolidado_total_rural_2023_postal ;
```

```sh
sudo docker run --rm --network host -v /tmp/sandbox:/tmp osgeo/gdal ogr2ogr  -overwrite -lco "FID=FID" -lco GEOMETRY_NAME=geometry -lco LAUNDER=NO -f "PostgreSQL" PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " /tmp/Consolidado_total_rural_2023.json
```

Natar uso do split_part.
```sql
CREATE TABLE consolidado_total_rural_2023_postal AS
SELECT "FID","COD_MPIO","X_LONG","Y_LAT","direccion_","DIRECC_NOR","Fecha_actu","VEREDA_V1","VEREDA_V2","Criterio_u", ((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code' ) AS osmcode, geometry
FROM "Consolidado_total_rural_2023"
;
```

Notar escape nas aspas duplas.
```sh
file_basename='Consolidado_total_rural_2023_con_osmcode'
pgsql2shp -k -f ${file_basename}.shp -h localhost -u postgres -P postgres dl03t_main "SELECT \"FID\",\"COD_MPIO\",\"X_LONG\",\"Y_LAT\",\"direccion_\",\"DIRECC_NOR\",\"Fecha_actu\",\"VEREDA_V1\",\"VEREDA_V2\",\"Criterio_u\", '15001-' || split_part(osmcode,'~',2) AS osmcode, geometry FROM consolidado_total_rural_2023_postal;"

mkdir ${file_basename}
mv ${file_basename}.{shp,cpg,dbf,prj,shx} ${file_basename}

zip -r ${file_basename}.zip ${file_basename}

rm -rf Consolidado_total_rural_2023_con_osmcode/
```