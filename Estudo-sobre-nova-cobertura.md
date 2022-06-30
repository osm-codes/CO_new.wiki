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

## Determinando a referencia da cobertura inicial utilizada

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

<a href="https://user-images.githubusercontent.com/41844788/176498992-0b909ebc-71bd-4be9-8e21-ab170ae07bcc.png"><img align="center" width="320" src="https://user-images.githubusercontent.com/41844788/176498992-0b909ebc-71bd-4be9-8e21-ab170ae07bcc.png"></a>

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

<a href="https://user-images.githubusercontent.com/41844788/176498889-1c217fa8-f17d-4902-b712-cfa275643fd0.png"><img align="center" width="320" src="https://user-images.githubusercontent.com/41844788/176498889-1c217fa8-f17d-4902-b712-cfa275643fd0.png"></a>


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

<a href="https://user-images.githubusercontent.com/41844788/176498763-7a426442-8adb-473a-9225-7ee5cd4c9a9b.png"><img align="center" width="320" src="https://user-images.githubusercontent.com/41844788/176498763-7a426442-8adb-473a-9225-7ee5cd4c9a9b.png"></a>

Assim, **4194304,1048576** é o canto inferior esquerdo do grid inicialmente utilizado na Colômbia.


## Nova cobertura

Referencia: **4180000,1035500** (canto inferior esquerdo)

Células removidas: T e X (da cobertura antiga)


A visualização do novo grid e da nova cobertura foram geradas com:
```sql
-- matriz retangular com 6 colunas e 8 linhas.
-- referencia: canto inferior esquerdo,
-- nível: l0 262144 metros
DROP VIEW IF EXISTS tmp.grid_co_new;
CREATE VIEW tmp.grid_co_new AS
  SELECT index, tmp.geom_from_ij(index,array[4180000,1035500],262144,9377,6) AS geom
  FROM generate_series(0,47) AS index
;

DROP TABLE tmp.L0_cell262km_new;
CREATE TABLE tmp.L0_cell262km_new AS
SELECT r.gid,
       r.index,
       s.gid_code,
       ('{"0": "00", "1": "01", "2": "02", "3": "03", "4": "04", "5": "05", "6": "06", "7": "07", "8": "08", "9": "09", "B": "0a", "C": "0b", "D": "0c", "F": "0d", "G": "0e", "H": "0f", "J": "10", "K": "11", "L": "12", "M": "13", "N": "14", "P": "15", "Q": "16", "R": "17", "S": "18", "T": "19", "U": "1a", "V": "1b", "W": "1c", "X": "1d", "Y": "1e", "Z": "1f"}'::jsonb)->>s.gid_code AS gid_code_hex,
       r.bbox,
       r.geom
FROM
(
  SELECT ROW_NUMBER() OVER(ORDER BY index/6 DESC, index%6 ASC) as gid,
         libgrid_co.cellGeom_to_bbox(geom) AS bbox,
         index,
         geom
  FROM tmp.grid_co_new
  WHERE (ST_Intersects(geom, (SELECT ST_Transform(geom,9377) FROM fdw_jurisdiction_geom WHERE isolabel_ext='CO') )
       AND index <> 42)   -- remove island
       OR index = 37
) r, LATERAL (SELECT libgrid_co.digitVal_to_digit(gid::int) AS gid_code) AS s
;
```

Nova cobertura:

<a href="https://user-images.githubusercontent.com/41844788/176753413-045d30dd-82aa-47f0-8b51-744d4d479505.png"><img align="center" width="320" src="https://user-images.githubusercontent.com/41844788/176753413-045d30dd-82aa-47f0-8b51-744d4d479505.png"></a>

Detalhe do buffer na célula **C**:

<a href="https://user-images.githubusercontent.com/41844788/176753071-926333dd-b581-4f5e-a58f-0ce4804519a6.png"><img align="center" width="320" src="https://user-images.githubusercontent.com/41844788/176753071-926333dd-b581-4f5e-a58f-0ce4804519a6.png"></a>


Detalhe do buffer na célula **N**:

<a href="https://user-images.githubusercontent.com/41844788/176753066-9f9e46ed-2402-4359-a8d4-8301fa38c0ad.png"><img align="center" width="320" src="https://user-images.githubusercontent.com/41844788/176753066-9f9e46ed-2402-4359-a8d4-8301fa38c0ad.png"></a>



Comparativo com a cobertura antiga:

<a href="https://user-images.githubusercontent.com/41844788/176760566-546e5d96-a71a-439e-a7ea-27ae446ad94f.png"><img align="center" width="320" src="https://user-images.githubusercontent.com/41844788/176760566-546e5d96-a71a-439e-a7ea-27ae446ad94f.png"></a>









----------------------

## Comentários

> Notar que foram suprimidas as células 2, T e X.

Não é tão notável, **qual o buffer que resta** nas extremidades que antes invadiam esses quadrantes? 

A cada exclusão precisamos saber quanto de buffer estamos colocando em risco. A análise acima está boa, mas **falta um resumo** destacando as perdas e ganhos.

Falta também a **visualização da cobertura reduzida**, destacando a nova cobertura **sem** as células eliminadas. 

PS: se no estudo acima alguma imagem é resultado final, ideal que ofereça um título bem claro, curto e objetivo sobre a figura, por exemplo "Cobertura sem o X"... Melhor ainda, um resumo final com imagens pequenas e **devidamente recortadas**,  destacando as 2 ou mais alternativas (acima ainda não está claro quantas e quais) que o relatório oferece.


> No entanto, a exclusão da célula 2 implica na não-cobertura de áreas de parques nacionais. Decidir se isso é conveniente.

Se é uma área de mar territorial, mais ainda uma área de proteção ambiental, não pode ser excluída. Vale manter em separado do continente (e representar como parte da "cobertura insular") para terem a liberdade de excluir de cartas ou articulações focadas na população, mas não exlcuir. 



