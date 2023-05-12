Ver na base dl06t_main.

## Tabelas para grades (cobertura base, L9, L11.5, L14 e L16.5):

```sql
DROP SCHEMA IF EXISTS gradestunja CASCADE;
CREATE SCHEMA gradestunja;

DROP VIEW gradestunja.jurisd;
CREATE VIEW gradestunja.jurisd AS
  SELECT 1 AS gid, ST_Transform(z.geom,9377) AS geom_transformed
  FROM optim.vw01full_jurisdiction_geom z
  WHERE isolabel_ext = 'CO-BOY-Tunja'
;

-- COVER L6.5, cobertura base
DROP TABLE gradestunja.cover0;
CREATE TABLE gradestunja.cover0 AS
  SELECT ROW_NUMBER() OVER (ORDER BY cindex) AS gid, a.cbits, (a.cbits::bit(10))::int AS jurisd_base_id, a.isolabel_ext, a.kx_prefix, a.cindex, a.is_contained, osmc.extract_cellbits(a.cbits) AS codebits,
        ST_SRID(a.geom) AS srid, osmc.extract_L0bits(b.cbits,b.isolabel_ext) AS l0code, b.bbox, a.geom
  FROM osmc.coverage a,
  LATERAL
  (
      SELECT bbox, cbits, isolabel_ext

      FROM osmc.coverage
      WHERE isolabel_ext = split_part('CO-BOY-Tunja','-',1) -- cobertura nacional apenas
      AND
        CASE
        WHEN isolabel_ext = 'CO' THEN ( ( osmc.extract_L0bits(cbits,'CO')         # osmc.extract_cellbits(a.cbits)::bit(4) ) = 0::bit(4) ) -- 1 dígitos base16h
        ELSE                          ( ( osmc.extract_L0bits(cbits,isolabel_ext) # osmc.extract_cellbits(a.cbits)::bit(8) ) = 0::bit(8) ) -- 2 dígitos base16h
        END
  ) b
  WHERE a.is_overlay IS FALSE AND a.isolabel_ext='CO-BOY-Tunja'
  ORDER BY cindex
;

-- COVER L9
DROP TABLE gradestunja.cover1;
CREATE TABLE gradestunja.cover1 AS
  SELECT ROW_NUMBER() OVER (ORDER BY code) AS gid, jurisd_base_id, isolabel_ext, kx_prefix, cindex, code, substring(code,1,length(code)-1) AS prefix, substring(code FROM length(code)) AS suffix, codebits, srid, bbox, geom
  FROM
  (
    SELECT jurisd_base_id, kx_prefix, regexp_replace(code,'^'||kx_prefix,cindex) AS code, codebits || la AS codebits, srid, bbox, isolabel_ext, cindex,
      ST_Intersection(geom,
          (
              SELECT ST_Transform(z.geom,e.srid) AS geom_transformed
              FROM optim.vw01full_jurisdiction_geom z
              WHERE isolabel_ext = e.isolabel_ext
          )
      ) AS geom
    FROM
    (
      SELECT bbox, srid, jurisd_base_id, kx_prefix, cindex, codebits, la, isolabel_ext,
              natcod.vbit_to_strstd( osmc.vbit_from_16h_to_vbit_b32nvu((codebits || la),jurisd_base_id),'32nvu') AS code,
              ggeohash.draw_cell_bybox(ggeohash.decode_box2(osmc.vbit_withoutL0(codebits,'CO') || la,bbox,false),false,srid) AS geom
      FROM gradestunja.cover0 c,
      unnest('{00000,00001,00010,00011,00100,00101,00110,00111,01000,01001,01010,01011,01100,01101,01110,01111,10000,10001,10010,10011,10100,10101,10110,10111,11000,11001,11010,11011,11100,11101,11110,11111}'::varbit[]) d(la)
    ) e
    WHERE
        ST_Intersects(
            (
                SELECT ST_Transform(z.geom,e.srid) AS geom_transformed
                FROM optim.vw01full_jurisdiction_geom z
                WHERE isolabel_ext = e.isolabel_ext
            )
        ,e.geom)
  ) f
  ORDER BY code
;

-- COVER L11.5
DROP TABLE gradestunja.cover2;
CREATE TABLE gradestunja.cover2 AS
  SELECT ROW_NUMBER() OVER (ORDER BY code) AS gid, jurisd_base_id, isolabel_ext, kx_prefix, cindex, code, substring(code,1,length(code)-1) AS prefix, substring(code FROM length(code)) AS suffix, codebits, srid, bbox, geom
  FROM
  (
    SELECT jurisd_base_id, kx_prefix, regexp_replace(code,'^'||kx_prefix,cindex) AS code, codebits || la AS codebits, srid, bbox, isolabel_ext, cindex,
      ST_Intersection(geom,
          (
              SELECT ST_Transform(z.geom,e.srid) AS geom_transformed
              FROM optim.vw01full_jurisdiction_geom z
              WHERE isolabel_ext = e.isolabel_ext
          )
      ) AS geom
    FROM
    (
      SELECT bbox, srid, jurisd_base_id, kx_prefix, cindex, codebits, la, isolabel_ext,
              natcod.vbit_to_strstd( osmc.vbit_from_16h_to_vbit_b32nvu((codebits || la),jurisd_base_id),'32nvu') AS code,
              ggeohash.draw_cell_bybox(ggeohash.decode_box2(osmc.vbit_withoutL0(codebits,'CO') || la,bbox,false),false,srid) AS geom
      FROM gradestunja.cover1 c,
      unnest('{00000,00001,00010,00011,00100,00101,00110,00111,01000,01001,01010,01011,01100,01101,01110,01111,10000,10001,10010,10011,10100,10101,10110,10111,11000,11001,11010,11011,11100,11101,11110,11111}'::varbit[]) d(la)
    ) e
    WHERE
        ST_Intersects(
            (
                SELECT ST_Transform(z.geom,e.srid) AS geom_transformed
                FROM optim.vw01full_jurisdiction_geom z
                WHERE isolabel_ext = e.isolabel_ext
            )
        ,e.geom)
  ) f
  ORDER BY code
;

-- COVER L14
DROP TABLE gradestunja.cover3;
CREATE TABLE gradestunja.cover3 AS
  SELECT ROW_NUMBER() OVER (ORDER BY code) AS gid, jurisd_base_id, isolabel_ext, kx_prefix, cindex, code, substring(code,1,length(code)-1) AS prefix, substring(code FROM length(code)) AS suffix, codebits, srid, bbox, geom
  FROM
  (
    SELECT jurisd_base_id, kx_prefix, regexp_replace(code,'^'||kx_prefix,cindex) AS code, codebits || la AS codebits, srid, bbox, isolabel_ext, cindex,
      ST_Intersection(geom,
          (
              SELECT ST_Transform(z.geom,e.srid) AS geom_transformed
              FROM optim.vw01full_jurisdiction_geom z
              WHERE isolabel_ext = e.isolabel_ext
          )
      ) AS geom
    FROM
    (
      SELECT bbox, srid, jurisd_base_id, kx_prefix, cindex, codebits, la, isolabel_ext,
              natcod.vbit_to_strstd( osmc.vbit_from_16h_to_vbit_b32nvu((codebits || la),jurisd_base_id),'32nvu') AS code,
              ggeohash.draw_cell_bybox(ggeohash.decode_box2(osmc.vbit_withoutL0(codebits,'CO') || la,bbox,false),false,srid) AS geom
      FROM gradestunja.cover2 c,
      unnest('{00000,00001,00010,00011,00100,00101,00110,00111,01000,01001,01010,01011,01100,01101,01110,01111,10000,10001,10010,10011,10100,10101,10110,10111,11000,11001,11010,11011,11100,11101,11110,11111}'::varbit[]) d(la)
    ) e
    WHERE
        ST_Intersects(
            (
                SELECT ST_Transform(z.geom,e.srid) AS geom_transformed
                FROM optim.vw01full_jurisdiction_geom z
                WHERE isolabel_ext = e.isolabel_ext
            )
        ,e.geom)
  ) f
  ORDER BY code
;

-- COVER L16.5
DROP TABLE gradestunja.cover4;
CREATE TABLE gradestunja.cover4 AS
  SELECT ROW_NUMBER() OVER (ORDER BY code) AS gid, jurisd_base_id, isolabel_ext, kx_prefix, cindex, code, substring(code,1,length(code)-1) AS prefix, substring(code FROM length(code)) AS suffix, codebits, srid, bbox, geom
  FROM
  (
    SELECT jurisd_base_id, kx_prefix, regexp_replace(code,'^'||kx_prefix,cindex) AS code, codebits || la AS codebits, srid, bbox, isolabel_ext, cindex,
      ST_Intersection(geom,
          (
              SELECT ST_Transform(z.geom,e.srid) AS geom_transformed
              FROM optim.vw01full_jurisdiction_geom z
              WHERE isolabel_ext = e.isolabel_ext
          )
      ) AS geom
    FROM
    (
      SELECT bbox, srid, jurisd_base_id, kx_prefix, cindex, codebits, la, isolabel_ext,
              natcod.vbit_to_strstd( osmc.vbit_from_16h_to_vbit_b32nvu((codebits || la),jurisd_base_id),'32nvu') AS code,
              ggeohash.draw_cell_bybox(ggeohash.decode_box2(osmc.vbit_withoutL0(codebits,'CO') || la,bbox,false),false,srid) AS geom
      FROM gradestunja.cover3 c,
      unnest('{00000,00001,00010,00011,00100,00101,00110,00111,01000,01001,01010,01011,01100,01101,01110,01111,10000,10001,10010,10011,10100,10101,10110,10111,11000,11001,11010,11011,11100,11101,11110,11111}'::varbit[]) d(la)
    ) e
    WHERE
        ST_Intersects(
            (
                SELECT ST_Transform(z.geom,e.srid) AS geom_transformed
                FROM optim.vw01full_jurisdiction_geom z
                WHERE isolabel_ext = e.isolabel_ext
            )
        ,e.geom)
  ) f
  ORDER BY code
;
```

## Cobertura L19 (1m), apenas centróides

```sql
-- COVER L19 (1m)
DROP TABLE gradestunja.cover5;
CREATE TABLE gradestunja.cover5 AS
  SELECT ROW_NUMBER() OVER (ORDER BY code) AS gid, jurisd_base_id, isolabel_ext, kx_prefix, cindex, code, substring(code,1,length(code)-1) AS prefix, substring(code FROM length(code)) AS suffix, codebits, srid, bbox, geom_centroid, geom
  FROM
  (
    SELECT jurisd_base_id, kx_prefix, regexp_replace(code,'^'||kx_prefix,cindex) AS code, codebits || la AS codebits, srid, bbox, isolabel_ext, cindex, geom, 
      -- ST_Intersection(geom,
      --     (
      --         SELECT ST_Transform(z.geom,e.srid) AS geom_transformed
      --         FROM optim.vw01full_jurisdiction_geom z
      --         WHERE isolabel_ext = e.isolabel_ext
      --     )
      -- ) AS geom
      ST_Centroid(geom) AS geom_centroid
    FROM
    (
      SELECT bbox, srid, jurisd_base_id, kx_prefix, cindex, codebits, la, isolabel_ext,
              natcod.vbit_to_strstd( osmc.vbit_from_16h_to_vbit_b32nvu((codebits || la),jurisd_base_id),'32nvu') AS code,
              ggeohash.draw_cell_bybox(ggeohash.decode_box2(osmc.vbit_withoutL0(codebits,'CO') || la,bbox,false),false,srid) AS geom
      FROM gradestunja.cover4 c,
      unnest('{00000,00001,00010,00011,00100,00101,00110,00111,01000,01001,01010,01011,01100,01101,01110,01111,10000,10001,10010,10011,10100,10101,10110,10111,11000,11001,11010,11011,11100,11101,11110,11111}'::varbit[]) d(la)
    ) e
    -- WHERE
    --     ST_Intersects(
    --         (
    --             SELECT ST_Transform(z.geom,e.srid) AS geom_transformed
    --             FROM optim.vw01full_jurisdiction_geom z
    --             WHERE isolabel_ext = e.isolabel_ext
    --         )
    --     ,e.geom)
  ) f
  ORDER BY code
;
```

## Gerar shapefiles

Cobertura base:

```sh
file_basename='tunjacover0'

pgsql2shp -k -f ${file_basename}.shp -h localhost -u postgres -P postgres dl06t_main "SELECT gid, jurisd_base_id, isolabel_ext, kx_prefix, cindex, geom  FROM gradestunja.cover0;"

mkdir ${file_basename}
mv ${file_basename}.{shp,cpg,dbf,prj,shx} ${file_basename}
zip -r ${file_basename}.zip ${file_basename}
rm -rf ${file_basename}
mv ${file_basename}.zip /var/www/test.osm.codes/_private/
```

Demais grades:

```sh
for i in $(seq 1 1 4)
do
    file_basename='tunjacover'${i}
    echo ${file_basename}

    pgsql2shp -k -f ${file_basename}.shp -h localhost -u postgres -P postgres dl06t_main "SELECT gid, jurisd_base_id, isolabel_ext, code, prefix, suffix, geom  FROM gradestunja.cover${i};"

    mkdir ${file_basename}
    mv ${file_basename}.{shp,cpg,dbf,prj,shx} ${file_basename}
    zip -r ${file_basename}.zip ${file_basename}
    rm -rf ${file_basename}
    mv ${file_basename}.zip /var/www/test.osm.codes/_private/
done
```

## Pontos Tunja

```sh
sudo docker run --rm --network host -v /tmp/sandbox:/tmp osgeo/gdal ogr2ogr -overwrite -lco GEOMETRY_NAME=geometry -lco LAUNDER=NO -lco SCHEMA=gradestunja -f "PostgreSQL" PG:" dbname='dl06t_main' host='localhost' port='5432' user='postgres' " /tmp/tunjafinal.geojson
```

```sql
CREATE TABLE gradestunja.tunjafinal_osmcode AS
SELECT "OBJECTID_1","OBJECTID","COD_MPIO","X_LONG","Y_LAT","direccion_","DIRECC_NOR","VEREDA_V2",codigo,codigo_ant, "Criterio_ubicacion", REPLACE(((osmc.encode_postal_co(ST_Transform(geometry,9377),0.5,0,'CO-BOY-Tunja')->'features')[0]->'properties'->>'short_code') ,'CO-15001~','15001-') AS osmcode, geometry
FROM gradestunja.tunjafinal
;
```

```sh
sudo docker run --rm --network host -v /tmp/sandbox:/tmp osgeo/gdal ogr2ogr -lco SIGNIFICANT_FIGURES=17 -f "GeoJSON" /tmp/tunjafinal_osmcode.geojson PG:"dbname='dl06t_main' host='localhost' port='5432' user='postgres'" "gradestunja.tunjafinal_osmcode"
```