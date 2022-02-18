Se diferencia de la [[Propuesta 1]] solo en que utiliza la [proyección rHEALPix](https://proj.org/operations/projections/rhealpix.html) (en lugar de la proyección Mercator).

[Cuadrícula](https://es.wikipedia.org/wiki/Malla_de_referencia) orientada a geocódigos [base32](https://en.wikipedia.org/wiki/Base32), conforme elección en curso em el [formulario de votación de geocódigo](https://forms.gle/WBebq4ZU6ZfQvGhHA) (¡participar!).

Adoptamos una **cobertura de 31+1 células** (del nivel jerárquico *L0*), siendo 31 continentais e 1 celda más grande con una cuadrícula independiente para las islas.

## Características de la cuadrícula de cobertura de esta propuesta
<img align="right" width="180" src="https://github.com/osm-codes/CO_new/blob/main/assets/powers2-grid.png">

* Mismas premissas que Proposta 1.
* Sistema de referencia espacial: [`'+proj=rhealpix'](https://proj.org/operations/projections/rhealpix.html)

* Caja de cuadrícula sin islas, definidas no SRID: <br/>`xmin = 4304477; ymin = 1089833; xmax = 5685106; ymax = 2957996`.

* Características de la jerarquía y del geocódigo:
  * Relación de refinamiento: `4` <br/>([conforme OGC](https://docs.opengeospatial.org/as/15-104r5/15-104r5.html) es la *"relación entre el número de células secundarias y las células madre"*).
  * Resolución del refinamento: tamaños de cuadrícula de [potencias de 2](https://github.com/osm-codes/CO_new/blob/main/assets/powers2-grid.png). (ver tabla ilustrativa)
  * Base de la representacion numérica: opcionales  `base32` e `base16h` (ver "Hierarchical cell codes" en [simulaciones](https://ppkrauss.github.io/Sfc4q/)).
  * Alfabeto: pendientes representantes de Colombia [contestar el formulario](https://forms.gle/WBebq4ZU6ZfQvGhHA).

* Tamaño del lado de la celda *L0*: `262,144 km`

* Ilustración, por cobertura *L0* con identificación secuencial decimal:

&nbsp;&nbsp;![](https://github.com/osm-codes/CO_new/raw/main/assets/grid_proposal-trial01-cover-L0.png)

Las células *L0* se someten a refinamiento recursivo:

***L1*** con 131km : ![](https://github.com/osm-codes/CO_new/raw/main/assets/grid_proposal-trial01-L1.png)

***L3*** con &nbsp;32km: ![](https://github.com/osm-codes/CO_new/raw/main/assets/grid_proposal-trial01-L3.png)

## Implementacion de la Ilustración

* SRID inserido por  [`pubLib05pgis-extraSRID.sql`](https://github.com/AddressForAll/pg_pubLib-v1/blob/main/src/pubLib05pgis-extraSRID.sql).

* Caja [definida por Luis](https://github.com/osm-codes/CO_new/issues/2#issuecomment-978145188), implementada con `ST_MakeEnvelope(4304477, 1089833, 5685106, 2957996, 9377)`.

* Cobertura de evaluación: según  [algoritmo ST_SquareGrid](https://postgis.net/docs/manual-dev/ST_SquareGrid.html), parametrizado por tamaño de 262144 metros.

Implementacion en SQL PostGIS de los niveles *L0* y *L1*.

```sql
CREATE extension IF NOT EXISTS postgis;

INSERT INTO spatial_ref_sys (srid, auth_name, auth_srid, proj4text, srtext) VALUES
  -- -- -- --
( -- rHEALPix:
  955001, -- arbitrary number, "DGGS projections" counter, from 955001 to 955099.
  'DGGS:01:rHEALPix',
  9377,
  '+proj=rhealpix +ellps=WGS84 +south_square=0 +north_square=2',
  NULL -- no srtext
)
ON CONFLICT DO NOTHING;


DROP table IF EXISTS co_new_trial2_L0_262km
  CASCADE;
CREATE TABLE co_new_trial2_L0_262km AS
 WITH grid AS ( -- Terrestrial box:
  SELECT size, (ST_SquareGrid(  size, ST_transform( ST_MakeEnvelope(4304477, 1089833, 5685106, 2957996, 9377), 955001)  )).*
  FROM (SELECT 262144 as size) t0
 )
  SELECT ROW_NUMBER() OVER() as gid,  geom
  FROM grid
  -- WHERE ST_Intersects(geom, (SELECT ST_Transform(geom,955001) FROM countries WHERE iso_a2='CO') )
;


--DELETE FROM co_new_trial1_L0_262km WHERE gid=3   -- remove island
;
UPDATE co_new_trial2_L0_262km SET gid=n
FROM (SELECT ROW_NUMBER() OVER() AS n, gid FROM co_new_trial2_L0_262km) t
WHERE co_new_trial2_L0_262km.gid=t.gid
;
-----

DROP TABLE IF EXISTS co_new_trial1_L1_131km
;
CREATE TABLE co_new_trial1_L1_131km AS
 WITH grids AS (
   SELECT DISTINCT geom FROM (
    SELECT (ST_SquareGrid(131072,cn.geom)).*
    FROM co_new_trial1_L0_262km cn
   ) t
  )
  SELECT ROW_NUMBER() OVER() as gid, geom
  FROM grids
  WHERE ST_Intersects(geom, (SELECT ST_Transform(geom,9377) FROM countries WHERE iso_a2='CO') )
;
```

Para mas niveles, *L2* y *L3* por ejemplo, solo repite el mismo procedimiento:
```sql
DROP TABLE IF EXISTS co_new_trial1_L2_65km
;
CREATE TABLE co_new_trial1_L2_65km AS
 WITH grids AS (
   SELECT DISTINCT geom FROM (
    SELECT (ST_SquareGrid(65536,cn.geom)).*
    FROM co_new_trial1_L1_131km cn
   ) t
  )
  SELECT ROW_NUMBER() OVER() as gid, geom
  FROM grids
  WHERE ST_Intersects(geom, (SELECT ST_Transform(geom,9377) FROM countries WHERE iso_a2='CO') )
;

DROP TABLE IF EXISTS co_new_trial1_L3_32km
;
CREATE TABLE co_new_trial1_L3_32km AS
 WITH grids AS (
   SELECT DISTINCT geom FROM (
    SELECT (ST_SquareGrid(32768,cn.geom)).*
    FROM co_new_trial1_L2_65km cn
   ) t
  )
  SELECT ROW_NUMBER() OVER() as gid, geom
  FROM grids
  WHERE ST_Intersects(geom, (SELECT ST_Transform(geom,9377) FROM countries WHERE iso_a2='CO') )
;
```
## Implementaciones con buena performance

Morton encode/decode:
* Go lang https://mmcloughlin.com/posts/geohash-assembly
* C++ lang https://github.com/Forceflow/libmorton
* ...