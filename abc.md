Ver em `dl20t_osmcodes`.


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

CREATE VIEW tmp.grid_co AS
 SELECT ROW_NUMBER() OVER() as gid, grid.*
  FROM ST_SquareGrid(  262144, ST_MakeEnvelope(4304477, 1089833, 5685106, 2957996, 9377)  ) AS grid
;

-- matriz retangular com 6 colunas e 8 linhas.
-- referencia: canto inferior esquerdo,
-- nível: l0 262144 metros
DROP VIEW IF EXISTS  tmp.vw_grid_test1_co;
CREATE VIEW tmp.vw_grid_test1_co AS
  SELECT lpad((index)::text,2,'0') AS gid,
        tmp.geom_from_ij(index,array[4304477,1089833],262144,9377,6) as geom
  FROM generate_series(0,47) as index
;



```

![diferenças](https://user-images.githubusercontent.com/41844788/176326695-7176e17d-48e9-447b-aeb2-70f053a0eb08.png)

