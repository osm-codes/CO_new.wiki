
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

Arquivo original Consolidado.gdb.zip

Arquivo retornado: consolidado.zip contendo shapefile para cada uma das camadas constantes no arquivo original.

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

Criação de schema para importar dados:

```sh
psql postgres://postgres@localhost/dl03t_main -c"DROP SCHEMA IF EXISTS abc123 CASCADE; CREATE SCHEMA abc123;"
```

Importação de dados:
```sh
sudo docker run --rm --network host -v /tmp/sandbox:/tmp osgeo/gdal ogr2ogr -progress -overwrite -lco SCHEMA=abc123 -lco GEOMETRY_NAME=geometry -lco LAUNDER=NO -f "PostgreSQL" PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " /tmp/Consolidado.gdb
```

Adição de coluna para armazenar osmcode:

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

Adição de osmcode a coluna criada anteriormente:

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
*UPDATE abc123."Consolidado_V1_2022" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
*UPDATE abc123."Consolidado_V2_2022" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
```

retornaram o erro:

```sql
ERROR:  transform: Invalid coordinate (2049)
```

por isso, foram utilizados "X_LONG","Y_LAT" no lugar de "geometry", como mostram os comandos a seguir:

```sql
UPDATE abc123."Consolidado_V1_2022" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(ST_SetSRID(ST_MakePoint("X_LONG","Y_LAT"),4686),9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
UPDATE abc123."Consolidado_V2_2022" SET osmcode=REPLACE(((osmc.encode_postal_co(ST_Transform(ST_SetSRID(ST_MakePoint("X_LONG","Y_LAT"),4686),9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-BOY-Tunja~','15001-');
```

Com a instalação atual da GDAL, não temos suporte ao drive fileGDB. Com isso não podemos escrever arquivos gdb. Assim, para gerar shapefiles para cada uma das camadas do arquivo original:


