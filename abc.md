Ver em `dl20t_osmcodes`.

## Algumas funções

```sql
DROP SCHEMA IF EXISTS tmp CASCADE;
CREATE SCHEMA tmp;

CREATE or replace FUNCTION tmp.ij_to_xy(
  index int,   -- índice, da esquerda para direita e de baixo para cima. inicia em zero.
  xy0 int[],   -- canto inferior esquerdo [x,y]
  side int,    -- lado da célula
  columns int  -- número de colunas da matriz
) RETURNS int[] AS $f$
  SELECT array[
    xy0[1] + (index%columns)*side,
    xy0[2] + (index/columns)*side
  ]
$f$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION tmp.ij_to_xy(int,int[],int,int)
 IS 'Coordenadas do centro da célula indexada por index.'
;
--select tmp.ij_to_xy(0,array[4304477,1089833],262144,6);

CREATE or replace FUNCTION tmp.geom_from_ij(
  index int,   -- índice, da esquerda para direita e de baixo para cima. inicia em zero.
  xy0 int[],   -- canto inferior esquerdo [x,y]
  side int,    -- lado da célula
  srid int,    -- srid
  columns int  -- número de colunas da matriz
  ) RETURNS geometry AS $f$
  SELECT str_ggeohash_draw_cell_bycenter(xy[1]+side/2,xy[2]+side/2,side/2,false,srid)
  FROM
  (
    SELECT tmp.ij_to_xy(index,xy0,side,columns) xy
  ) t
$f$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION tmp.geom_from_ij(int,int[],int,int,int)
 IS 'Geometria da célula indexada por index.'
;

/*
CREATE FUNCTION tmp.xyS_collapseTo_ijS(x int, y int, s int) RETURNS int[] AS $f$
  SELECT array[ (x-2800000)/s, (y-7350000)/s, s ] -- entender os números mágicos
$f$ LANGUAGE SQL IMMUTABLE;

CREATE FUNCTION tmp.xyS_collapseTo_ijS(xyS int[]) RETURNS int[] AS $wrap$
  SELECT tmp.xys_collapseTo_ijs(xyS[1],xyS[2],xyS[3])
$wrap$ LANGUAGE SQL IMMUTABLE;

CREATE FUNCTION tmp.xy_to_quadrante(x int, y int, s int) RETURNS int AS $f$
  SELECT 10*ij[2] + ij[1]
  FROM ( SELECT tmp.xyS_collapseTo_ijS(x,y,s) ) t(ij)
$f$ LANGUAGE SQL IMMUTABLE;

CREATE FUNCTION tmp.xy_to_quadrante(xyd int[]) RETURNS int AS $wrap$
  SELECT tmp.xy_to_quadrante(xyd[1],xyd[2],xyd[3])
$wrap$ LANGUAGE SQL IMMUTABLE;
*/

CREATE VIEW tmp.jurisdiction_co AS
SELECT * FROM fdw_jurisdiction_geom WHERE isolabel_ext='CO';

```

## Determinando a referencia do grid atual


Gerar um grid com _ST_SquareGrid_ com os [limites atuais da caixa](https://github.com/osm-codes/CO_new/issues/2), utilizando:

```sql
CREATE VIEW tmp.grid_co AS
 SELECT ROW_NUMBER() OVER() as gid, grid.*
  FROM ST_SquareGrid(  262144, ST_MakeEnvelope(4304477, 1089833, 5685106, 2957996, 9377)  ) AS grid
;

SELECT ST_AsText((dp).geom) as g
FROM (SELECT ST_DumpPoints(geom) AS dp FROM tmp.grid_co WHERE gid=1  ) t1
;
           g            
------------------------
 POINT(4194304 1048576)
 POINT(4194304 1310720)
 POINT(4456448 1310720)
 POINT(4456448 1048576)
 POINT(4194304 1048576)
(5 rows)

CREATE VIEW tmp.points_xy0 AS
 SELECT ROW_NUMBER() OVER() as gid, (dp).geom as g
FROM (SELECT ST_DumpPoints(geom) AS dp FROM tmp.grid_co WHERE gid=1  ) t1
;
```
produz um grid com canto inferior esquerdo `4194304, 1048576`, indicando que _ST_SquareGrid_ **não** gera um grid _inscrito_ no retângulo dado no _ST_MakeEnvelope_. Ele pode ser visto na imagem a seguir, com a jurisdição e as células L0 sobrepondo-o:

![grid atual](https://user-images.githubusercontent.com/41844788/176498992-0b909ebc-71bd-4be9-8e21-ab170ae07bcc.png)



Por outro lado, um grid gerado com `tmp.geom_from_ij` e tendo como referencia `4304477,1089833` _não_ casa com o grid gerado em `tmp.grid_co`:

```sql
DROP VIEW IF EXISTS  tmp.vw_grid_test1_co;
CREATE VIEW tmp.vw_grid_test1_co AS
  SELECT lpad((index)::text,2,'0') AS gid,
        tmp.geom_from_ij(index,array[4304477,1089833],262144,9377,6) as geom
  FROM generate_series(0,47) as index
;

SELECT ST_AsText((dp).geom) as g
FROM (SELECT ST_DumpPoints(geom) AS dp FROM tmp.vw_grid_test1_co WHERE gid='00') t1
;
           g            
------------------------
 POINT(4304477 1089833)
 POINT(4304477 1351977)
 POINT(4566621 1351977)
 POINT(4566621 1089833)
 POINT(4304477 1089833)
(5 rows)
```
Isso pode ser visto também na imagem:
![Deslocamento entre grids](https://user-images.githubusercontent.com/41844788/176498889-1c217fa8-f17d-4902-b712-cfa275643fd0.png)


Já um grid gerado com `tmp.geom_from_ij` e tendo como referencia `4194304,1048576` **casa** com o grid gerado em `tmp.grid_co`:

```sql
DROP VIEW IF EXISTS  tmp.vw_grid_test2_co;
CREATE VIEW tmp.vw_grid_test2_co AS
  SELECT lpad((index)::text,2,'0') AS gid,
        tmp.geom_from_ij(index,array[4194304,1048576],262144,9377,6) as geom
  FROM generate_series(0,47) as index
;

SELECT ST_AsText((dp).geom) as g
FROM (SELECT ST_DumpPoints(geom) AS dp FROM tmp.vw_grid_test2_co WHERE gid='00') t1
;
           g            
------------------------
 POINT(4194304 1048576)
 POINT(4194304 1310720)
 POINT(4456448 1310720)
 POINT(4456448 1048576)
 POINT(4194304 1048576)
(5 rows)
```
Conforme a imagem (reparar nos layer habilitados no qgis):
![grid sobrepostos](https://user-images.githubusercontent.com/41844788/176498763-7a426442-8adb-473a-9225-7ee5cd4c9a9b.png)




Assim **4194304,1048576** é o canto inferior esquerdo do grid atualmente utilizado na Colômbia.


## shift no grid atual
