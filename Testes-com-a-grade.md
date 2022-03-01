
## Geração de grades a partir de polígonos
Duas regiões foram analisadas:
* Montanitas https://www.openstreetmap.org/#map=19/3.45997/-76.57543
* e Soledad.

```sql
DROP TABLE fredy2022_Montanitas;
DROP TABLE fredy2022_grid_montanitas_4digits;
DROP TABLE fredy2022_grid_montanitas_5digits;
DROP TABLE fredy2022_grid_montanitas_6digits;
DROP TABLE fredy2022_grid_montanitas_sample7digits;

DROP TABLE fredy2022_Soledad_6digits;
DROP TABLE fredy2022_grid_Soledad_6digits;
DROP TABLE fredy2022_grid_Soledad_7digits;
------

CREATE TABLE fredy2022_Montanitas AS
 SELECT ST_SetSRID( ST_GeomFromText('POLYGON((-76.57770034945 3.46103000261,-76.57391243547 3.46103208489,-76.57390575999 3.45834677198,-76.57770076667 3.45834677198,-76.57770034945 3.46103000261))')  ,4326) AS geom
;

CREATE TABLE fredy2022_grid_montanitas_4digits AS
 SELECT g.gid, g.code, substr(g.code,5) AS short_code,
        ST_Area(g.geom) as area,
        round(2*SQRT(ST_Area(g.geom)/pi()),2)::float as diameter,
        ST_Transform(g.geom,4326) as geom
 FROM fredy2022_Montanitas t, LATERAL  libgrid_co.gridGeoms_fromGeom( t.geom, 4, 100 ) g
; -- 6 rows

CREATE TABLE fredy2022_grid_montanitas_5digits AS
  SELECT g.gid, g.code, substr(g.code,5) AS short_code,
         ST_Area(g.geom) as area,
         round(2*SQRT(ST_Area(g.geom)/pi()),2)::float as diameter,
         ST_Transform(g.geom,4326) as geom
  FROM fredy2022_Montanitas t, LATERAL  libgrid_co.gridGeoms_fromGeom( t.geom, 5, 1000 ) g
; -- 70 rows

CREATE TABLE fredy2022_grid_montanitas_6digits AS
  SELECT g.gid, g.code, substr(g.code,5) AS short_code,
         ST_Area(g.geom) as area,
         round(2*SQRT(ST_Area(g.geom)/pi()),2)::float as diameter,
         ST_Transform(g.geom,4326) as geom
  FROM fredy2022_Montanitas t, LATERAL  libgrid_co.gridGeoms_fromGeom( t.geom, 6, 30000 ) g
; -- 2014 rows

CREATE TABLE fredy2022_grid_montanitas_sample7digits AS
  SELECT g.gid, g.code, substr(g.code,5) AS short_code,
         ST_Area(g.geom) as area,
         round(2*SQRT(ST_Area(g.geom)/pi()),2)::float as diameter,
         ST_Transform(g.geom,4326) as geom
  FROM fredy2022_Montanitas t, LATERAL  libgrid_co.gridGeoms_fromGeom( t.geom, 7, 100000 ) g
; -- 54756 rows

SELECT write_geoJSONb_Features(  -- 4
  'fredy2022_grid_montanitas_4digits',
  '/tmp/fredy2022_grid_montanitas_4digits.geojson',
  't1.geom',
  'gid,code,short_code,area,diameter'
  )
;
SELECT write_geoJSONb_Features( -- 5
  'fredy2022_grid_montanitas_5digits',
  '/tmp/fredy2022_grid_montanitas_5digits.geojson',
  't1.geom',
  'gid,code,short_code,area,diameter'
  )
;
SELECT write_geoJSONb_Features( -- 6
  'fredy2022_grid_montanitas_6digits',
  '/tmp/fredy2022_grid_montanitas_6digits.geojson',
  't1.geom',
  'gid,code,short_code,area,diameter'
  )
;
SELECT write_geoJSONb_Features( -- 7
  'fredy2022_grid_montanitas_sample7digits',
  '/tmp/fredy2022_grid_montanitas_sample7digits.geojson',
  't1.geom',
  'gid,code,short_code,area,diameter'
  )
;
-----

CREATE TABLE fredy2022_Soledad AS
 SELECT ST_SetSRID( ST_GeomFromText('POLYGON((-74.7634165 10.9331195,-74.7605908 10.9325368,-74.7593133 10.9311821,-74.7593621 10.9297002,-74.7604345 10.9288227,-74.7607410 10.9286512,-74.7613100 10.9293206,-74.7615191 10.9305337,-74.7630418 10.9305170,-74.7636274 10.9318221,-74.7634165 10.9331195))')  ,4326) AS geom
;

CREATE TABLE fredy2022_grid_Soledad_6digits AS
  SELECT g.gid, g.code, substr(g.code,5) AS short_code,
         ST_Area(g.geom) as area,
         round(2*SQRT(ST_Area(g.geom)/pi()),2)::float as diameter,
         ST_Transform(g.geom,4326) as geom
  FROM fredy2022_Soledad t, LATERAL  libgrid_co.gridGeoms_fromGeom( t.geom, 6, 60000 ) g
; -- 2204 rows

CREATE TABLE fredy2022_grid_Soledad_7digits AS
  SELECT g.gid, g.code, substr(g.code,5) AS short_code,
         ST_Area(g.geom) as area,
         round(2*SQRT(ST_Area(g.geom)/pi()),2)::float as diameter,
         ST_Transform(g.geom,4326) as geom
  FROM fredy2022_Soledad t, LATERAL  libgrid_co.gridGeoms_fromGeom( t.geom, 7, 160000 ) g
; -- 66075 rows

SELECT write_geoJSONb_Features( -- 6
  'fredy2022_grid_Soledad_6digits',
  '/tmp/fredy2022_grid_Soledad_6digits.geojson',
  't1.geom',
  'gid,code,short_code,area,diameter'
  )
;
SELECT write_geoJSONb_Features( -- 7
  'fredy2022_grid_Soledad_7digits',
  '/tmp/fredy2022_grid_Soledad_7digits.geojson',
  't1.geom',
  'gid,code,short_code,area,diameter'
  )
;
```