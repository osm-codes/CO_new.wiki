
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


## Terceira versão

Passos utilizados na inserção de osmcode em camadas de um arquivo gdb.

**Arquivo original**: _Consolidado.gdb.zip_

**Arquivo retornado**: _consolidado.zip_ contendo _shapefile_ para cada uma das camadas constantes no arquivo original.


Infos do arquivo original:

```sh
ogrinfo Consolidado180323.gdb.zip 
INFO: Open of `Consolidado180323.gdb.zip'
      using driver `OpenFileGDB' successful.
Layer: Veredas_1081 (Point)
Layer: Veredas_2547 (Point)
Layer: Vereda_TrasdelAlto_530 (Point)
Layer: Vereda_TrasDelAlto_449 (Point)
Layer: Vereda_Pirigua709 (Point)
Layer: Consolidado_V1_2022 (Point)
Layer: Consolidado_Insumo_rural_2022 (Point)
Layer: Consolidado_V3_2022 (Point)
Layer: Vereda_TrasDelAlto_449_N8 (Point)
Layer: Vereda_Runta_1125_N0 (Point)
Layer: Vereda_Runta_444_N7 (Point)
Layer: Vereda_Pirgua_1413_N0 (Point)
Layer: Vereda_Pirgua_319_N6 (Point)
Layer: Vereda_LaLajita_67_N5 (Point)
Layer: Vereda_LaHoya_192_N4 (Point)
Layer: Vereda_Porvenir_169_N3 (Point)
Layer: Vereda_ChorroBlanco_247_N2 (Point)
Layer: Vereda_Baron_1172_N1 (Point)
Layer: Consolidado_Resultado_rural_2022 (Point)
Layer: Posibles_puntos_nulos (Point)
Layer: Posibles_puntos_nulos_v2 (Point)
Layer: Consolidado_Resultado_rural_2022_2 (Point)
Layer: Consolidado_Resultado_rural_2022_final (Point)
Layer: Export_Output (Multi Polygon)
Layer: Export_Output_2 (Point)
Group Topologia:
  Layer: Consolidado_V2_2022 (Point)
```

Criação de _schema_ para importar dados:

```sh
psql postgres://postgres@localhost/dl03t_main -c"DROP SCHEMA IF EXISTS abc123 CASCADE; CREATE SCHEMA abc123;"
```

Importação de dados:

```sh
sudo docker run --rm --network host -v /tmp/sandbox:/tmp osgeo/gdal ogr2ogr -progress -overwrite -lco SCHEMA=abc123 -lco GEOMETRY_NAME=geometry -lco LAUNDER=NO -f "PostgreSQL" PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " /tmp/Consolidado.gdb
```

Adição de coluna para armazenar _osmcode_:

```sh
psql postgres://postgres@localhost/dl03t_main -c" \
ALTER TABLE abc123.\"Veredas_1081\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Veredas_2547\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Vereda_TrasdelAlto_530\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Vereda_TrasDelAlto_449\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Vereda_Pirigua709\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Consolidado_V1_2022\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Consolidado_Insumo_rural_2022\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Consolidado_V3_2022\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Vereda_TrasDelAlto_449_N8\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Vereda_Runta_1125_N0\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Vereda_Runta_444_N7\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Vereda_Pirgua_1413_N0\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Vereda_Pirgua_319_N6\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Vereda_LaLajita_67_N5\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Vereda_LaHoya_192_N4\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Vereda_Porvenir_169_N3\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Vereda_ChorroBlanco_247_N2\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Vereda_Baron_1172_N1\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Consolidado_Resultado_rural_2022\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Posibles_puntos_nulos\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Posibles_puntos_nulos_v2\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Consolidado_Resultado_rural_2022_2\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Consolidado_Resultado_rural_2022_final\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Export_Output\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Export_Output_2\" ADD COLUMN osmcode TEXT DEFAULT NULL; \
ALTER TABLE abc123.\"Consolidado_V2_2022\" ADD COLUMN osmcode TEXT DEFAULT NULL;"
```

Adição de _osmcode_ a coluna criada anteriormente:

```sql
UPDATE abc123."Veredas_1081" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Veredas_2547" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Vereda_TrasDelAlto_449" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Vereda_Pirigua709" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Consolidado_Insumo_rural_2022" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Consolidado_V3_2022" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Vereda_TrasDelAlto_449_N8" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Vereda_Runta_1125_N0" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Vereda_Runta_444_N7" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Vereda_Pirgua_1413_N0" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Vereda_Pirgua_319_N6" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Vereda_LaLajita_67_N5" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Vereda_LaHoya_192_N4" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Vereda_Porvenir_169_N3" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Vereda_ChorroBlanco_247_N2" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Vereda_Baron_1172_N1" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Consolidado_Resultado_rural_2022" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Posibles_puntos_nulos" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Posibles_puntos_nulos_v2" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Consolidado_Resultado_rural_2022_2" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Consolidado_Resultado_rural_2022_final" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Export_Output_2" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Export_Output" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(ST_PointOnSurface(geometry),9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Vereda_TrasdelAlto_530" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
```

Os seguinte comandos

```sql
UPDATE abc123."Consolidado_V1_2022" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Consolidado_V2_2022" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
```

retornaram o erro:

```sql
ERROR:  transform: Invalid coordinate (2049)
```

por isso, foram utilizados "X_LONG" e"Y_LAT" no lugar de "geometry", como mostram os comandos a seguir:

```sql
UPDATE abc123."Consolidado_V1_2022" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(ST_SetSRID(ST_MakePoint("X_LONG","Y_LAT"),4686),9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Consolidado_V2_2022" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(ST_SetSRID(ST_MakePoint("X_LONG","Y_LAT"),4686),9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
```


Após a adição do _osmcode_, passamos para exportar os dados no formato original _gdb_. Porém, com a instalação atual da GDAL ([ver](https://gis.stackexchange.com/questions/165305/how-to-export-esri-geodatabase-format-gdb-from-postgis)), aparentemente não temos suporte ao _drive_ _fileGDB_. Com isso não podemos escrever arquivos _gdb_. Assim, se optou por gerar _shapefile_ para cada uma das camadas do arquivo original da seguinte forma (output dos comando omitida):

```sh
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Veredas_1081.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Veredas_1081"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Veredas_2547.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Veredas_2547"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Vereda_TrasdelAlto_530.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Vereda_TrasdelAlto_530"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Vereda_TrasDelAlto_449.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Vereda_TrasDelAlto_449"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Vereda_Pirigua709.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Vereda_Pirigua709"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Consolidado_V1_2022.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Consolidado_V1_2022"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Consolidado_V3_2022.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Consolidado_V3_2022"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Vereda_TrasDelAlto_449_N8.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Vereda_TrasDelAlto_449_N8"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Vereda_Runta_1125_N0.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Vereda_Runta_1125_N0"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Vereda_Runta_444_N7.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Vereda_Runta_444_N7"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Vereda_Pirgua_1413_N0.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Vereda_Pirgua_1413_N0"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Vereda_Pirgua_319_N6.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Vereda_Pirgua_319_N6"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Vereda_LaLajita_67_N5.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Vereda_LaLajita_67_N5"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Vereda_LaHoya_192_N4.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Vereda_LaHoya_192_N4"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Vereda_Porvenir_169_N3.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Vereda_Porvenir_169_N3"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Vereda_ChorroBlanco_247_N2.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Vereda_ChorroBlanco_247_N2"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Vereda_Baron_1172_N1.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Vereda_Baron_1172_N1"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Posibles_puntos_nulos_v2.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Posibles_puntos_nulos_v2"
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Consolidado_V2_2022.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Consolidado_V2_2022"
```

Em alguns casos, a geração de camadas gerou avisos e normalizações em campos. Para esses casos é exibido o output da linha de comando a seguir:

```sh
sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Consolidado_Insumo_rural_2022.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Consolidado_Insumo_rural_2022"
Warning 6: Normalized/laundered field name: 'Verificacion' to 'Verificaci'
0...10...20...30...40...50...60...70...80...90...100 - done.

sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Consolidado_Resultado_rural_2022.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Consolidado_Resultado_rural_2022"
Warning 6: Normalized/laundered field name: 'Verificacion' to 'Verificaci'
0...10...20...30...40...50...60...70...80...90...100 - done.

sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Posibles_puntos_nulos.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Posibles_puntos_nulos"
Warning 6: Normalized/laundered field name: 'Verificacion' to 'Verificaci'
0...10...20...30...40...50...60...70...80...90...100 - done.

sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Consolidado_Resultado_rural_2022_2.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Consolidado_Resultado_rural_2022_2"
Warning 1: The output driver does not natively support DateTime type for field Anio_registro. Misconversion can happen. -mapFieldType can be used to control field type conversion.
Warning 6: Normalized/laundered field name: 'Anio_registro' to 'Anio_regis'
Warning 6: Field Anio_regis create as date field, though DateTime requested.
0...10...20...30...40...50...60...70...80...90...100 - done.

sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Consolidado_Resultado_rural_2022_final.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Consolidado_Resultado_rural_2022_final"
Warning 1: The output driver does not natively support DateTime type for field Fecha_actualizacion. Misconversion can happen. -mapFieldType can be used to control field type conversion.
Warning 6: Normalized/laundered field name: 'Fecha_actualizacion' to 'Fecha_actu'
Warning 6: Field Fecha_actu create as date field, though DateTime requested.
0...10...20...30...40...50...60...70...80...90...100 - done.

sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Export_Output.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Export_Output"
Warning 1: The output driver does not natively support DateTime type for field fecha_log. Misconversion can happen. -mapFieldType can be used to control field type conversion.
Warning 6: Field fecha_log create as date field, though DateTime requested.
Warning 6: Normalized/laundered field name: 'Shape_Length' to 'Shape_Le_2'
0...10...20...30...40...50...60...70...80...90...100 - done.

sudo docker run --rm --network host -v /tmp/sandbox/a:/tmp osgeo/gdal ogr2ogr -progress -f "ESRI Shapefile" /tmp/Export_Output_2.shp PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " abc123."Export_Output_2"
Warning 1: The output driver does not natively support DateTime type for field Fecha_actu. Misconversion can happen. -mapFieldType can be used to control field type conversion.
Warning 6: Field Fecha_actu create as date field, though DateTime requested.
Warning 6: Normalized/laundered field name: 'Ya_existente' to 'Ya_existen'
0...10...20...30...40...50...60...70...80...90...100 - done.
```

É importante salientar que se utilizou _ogr2ogr_ pela facilidade de gerar os arquivos dada a _urgencia da demanda_. No entanto, seria melhor usar _pgsql2shp_ para tal finalidade.

Outro observação importante é que para camadas com polígonos foi obtido o _osmcode_ a partir do ponto _ST_PointOnSurface(geometry)_.
