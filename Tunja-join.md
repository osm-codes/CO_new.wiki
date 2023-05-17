## Carregar arquivos
```sh
shp2pgsql -D -s 4686  PlacasDRural/PlacasDRural.shp abc.placasdrural | psql -q postgres://postgres@localhost/dl06t_main

sudo docker run --rm --network host -v /tmp/sandbox:/tmp osgeo/gdal ogr2ogr -overwrite -lco LAUNDER=NO -lco SCHEMA=abc -f "PostgreSQL" PG:" dbname='dl06t_main' host='localhost' port='5432' user='postgres' " /tmp/points-with-proposed-addresses.geojson
```

## Join
```sql
dl06t_main=# select count(*) from abc.placasdrural;
 count
-------
  4513
(1 row)

dl06t_main=# select count(*) from abc.tunjafinal;
 count
-------
  4513
(1 row)


CREATE TABLE abc.tunjafinal_with_osmcodes1m AS
SELECT "OBJECTID_1","OBJECTID","COD_MPIO","X_LONG","Y_LAT","direccion_","DIRECC_NOR","VEREDA_V2","codigo","codigo_ant","Criterio_ubicacion","divipola",
(REPLACE(((osmc.encode_postal_co(ST_Transform(geom,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-15001~','')) AS "osmcode",
NULL AS osmc_error,
"door_number","main_road","secondary_road","weight","vereda","p_addres",geom
FROM
(
    SELECT a."OBJECTID_1",a."OBJECTID",a."COD_MPIO",a."X_LONG",a."Y_LAT",a."direccion_",a."DIRECC_NOR",a."VEREDA_V2",a."codigo",a."codigo_ant",a."Criterio_ubicacion",a."divipola",a."osmcode",a."door_number",a."main_road",a."secondary_road",a."weight",a."vereda",a."p_addres",b.geom
    FROM abc.tunjafinal a
    LEFT JOIN abc.placasdrural b
    ON a.codigo = b.codigo
) c
;

dl06t_main=# SELECT substring(osmcode,1,5), count(*)
FROM abc.tunjafinal_with_osmcodes1m
WHERE osmcode IS NOT NULL
GROUP BY substring(osmcode,1,5)
HAVING count(*) > 1;
 substring | count
-----------+-------
 6GFCS     |     2
 2R2WG     |     2
 1YTBN     |     2
(3 rows)

dl06t_main=#

CREATE TABLE abc.tunjafinal_with_osmcodes5m AS
SELECT "OBJECTID_1","OBJECTID","COD_MPIO","X_LONG","Y_LAT","direccion_","DIRECC_NOR","VEREDA_V2","codigo","codigo_ant","Criterio_ubicacion","divipola",

CASE
WHEN substring(osmcode,1,5) IN
(
    SELECT substring(osmcode,1,5)
    FROM abc.tunjafinal_with_osmcodes1m
    WHERE osmcode IS NOT NULL
    GROUP BY substring(osmcode,1,5)
    HAVING count(*) > 1
)
THEN osmcode
ELSE substring(osmcode,1,5)
END AS osmcode,

CASE
WHEN osmcode IS NULL
THEN 'Punto fuera del polígono.'
WHEN substring(osmcode,1,5) IN
(
    SELECT substring(osmcode,1,5)
    FROM abc.tunjafinal_with_osmcodes1m
    WHERE osmcode IS NOT NULL
    GROUP BY substring(osmcode,1,5)
    HAVING count(*) > 1
)
THEN 'Resolución de 1m'
ELSE osmc_error
END AS osmc_error,
"door_number","main_road","secondary_road","weight","vereda","p_addres",geom

FROM abc.tunjafinal_with_osmcodes1m
;

SELECT osmcode, count(*)
FROM abc.tunjafinal_with_osmcodes5m
GROUP BY osmcode
HAVING count(*) > 1;
```

## Exportar pra geojson
```sh
sudo docker run --rm --network host -v /tmp/sandbox:/tmp osgeo/gdal ogr2ogr -lco SIGNIFICANT_FIGURES=17 -f "GeoJSON" /tmp/tunjafinal_osmcode.geojson PG:"dbname='dl06t_main' host='localhost' port='5432' user='postgres'" "abc.tunjafinal_with_osmcodes5m"
```