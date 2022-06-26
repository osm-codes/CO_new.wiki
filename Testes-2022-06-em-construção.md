Functions from https://gist.github.com/ppKrauss/3810651 and old stack:
* shapedescr_sizes
* shapedescr_sizes_tr
* st_pointbuffer_width

```sql
SELECT osm_id, isolabel_ext, name, km2, side_estim, d_estim, round(sqrt(km2),1) as side
FROM (
  SELECT osm_id, isolabel_ext, name,
         round(st_area(geom,true)/1000000.0) as km2,
         round(2*st_pointbuffer_width(geom,4)/1000.0, 2) as side_estim,
         round(2*st_pointbuffer_width(geom,400)/1000.0, 2) as d_estim
  FROM optim.vw01full_jurisdiction_geom
  WHERE isolabel_ext like 'CO-%-%'
limit 500
) t
WHERE km2 < 500
ORDER BY 4;

-------lixo
SELECT osm_id, isolabel_ext, name, km2, round(sqrt(km2),1) as side,
       -- 0.00045º is about 50m, so 1 m is 0.000009º
       -- round(shape_descr[1]/0.000009)/1000 as "L_estim_km", round(shape_descr[2]/0.000009)/1000  as "H_estim_km",
       round( abs( shape_descr[1] -  shape_descr[2] )/0.000009 )/1000 as lh_diff,
       shape_descr[6] as lh_diff_err
FROM (
  SELECT osm_id, isolabel_ext, name,
         round(st_area(geom,true)/1000000.0) as km2,
         shapedescr_sizes(geom,6,50) as shape_descr
  FROM optim.vw01full_jurisdiction_geom
  WHERE isolabel_ext like 'CO-%-%'
limit 500
) t
WHERE km2 < 500
ORDER BY 4;
-- bom:
SELECT osm_id, isolabel_ext, name, km2, round(sqrt(km2),1) as side,
       -- 0.00045º is about 50m, so 1 m is 0.000009º (equator) .. or 0.000012º (near)
       --round(shape_descr[1]/0.000009)/1000 as "L_estim_km", round(shape_descr[2]/0.000009)/1000  as "H_estim_km",
       round( abs( shape_descr[1] -  shape_descr[2] )/0.000012 )/1000 as fator_alongamento 
         -- fator menor que 2 cabe num quadrado, portanto não precisa indexar, maior requer retangulo longo
FROM (                              
  SELECT osm_id, isolabel_ext, name,
         round(st_area(geom,true)/1000000.0) as km2,
         shapedescr_sizes(geom,6,50) as shape_descr
  FROM optim.vw01full_jurisdiction_geom
  WHERE isolabel_ext like 'CO-%-%'
limit 500                         
) t
WHERE km2 < 500
ORDER BY 6;

```
------

## Code review

```sql
DROP FUNCTION IF EXISTS st_pointbuffer_width;
-- from https://gis.stackexchange.com/a/34232/7505

CREATE FUNCTION st_pointbuffer_width(
  g geometry,
  N integer DEFAULT 8,
  to_metric boolean default true
) RETURNS float AS $$
   -- Returns the value of W in the approximation "g ~ ST_Buffer(ST_Centroid(g),W,'quad_segs=N')"
   -- where N>0 indicates the reference-shape, 1=square, 2=heptagon, ... circle.
   --
   SELECT sqrt(  area/(0.5*n*sin(2*pi()/n))  )
   FROM ( SELECT ST_Area($1,to_metric) as area, 
                 (CASE WHEN $2<=1 THEN 4 ELSE 4*$2 END)::float as n
   ) as t;
$$ LANGUAGE SQL immutable;
```

Functions shapedescr_sizes AND  shapedescr_sizes_tr:

```sql
DROP FUNCTION IF EXISTS shapedescr_sizes;
--DROP FUNCTION IF EXISTS shapedescr_sizes_tr(geometry, integer, integer);
--DROP FUNCTION IF EXISTS shapedescr_sizes_tr;

CREATE FUNCTION shapedescr_sizes(
    -- Shape-descriptor "as rectangle" for geometry description by sizes. 
    gbase geometry,              -- input
    -- p_seqs integer DEFAULT 8,    -- deprecated? for st_buffer(g,w,p_seqs) or point-buffer inference 
    -- p_shape varchar DEFAULT '',  -- will be endcap indicator
    p_decplacesof_zero integer DEFAULT 6, -- precision of zero when rounding delta
    p_dwmin float DEFAULT 99999999.0,     -- change to ex. 0.0001, if to use.
    p_deltaimpact float DEFAULT 9999.0    -- internal (maximized by probability of negative delta)
)  RETURNS float[] AS $f$
  DECLARE
    ret float[];
    dw float;
    b float;
    L_estim float;
    H_estim float;
    aorig float;
    gaux geometry;
    g1 geometry;
    A0 float;
    A1 float;
    c float;
    delta float;
    per float;
    errcod float;
  BEGIN
    errcod=0.0;
    IF gbase IS NULL OR NOT(ST_IsClosed(gbase)) THEN
        errcod=1;                  -- ERROR1 (die)
        RAISE EXCEPTION 'error %: invalid input geometry',errcod;
    END IF;
    A0 := ST_Area(gbase);
    per := st_perimeter(gbase);
    dw := sqrt(A0)/p_deltaimpact;
    IF dw>p_dwmin THEN dw:=p_dwmin; END IF; -- is max? (never used on WGS84 geoms)
    g1 = ST_Buffer(gbase,dw);
    A1 = ST_area(g1);
    IF A0>A1 THEN 
        errcod=10;                 -- ERROR2 (die)
        RAISE EXCEPTION 'error %: invalid buffer/geometry with A0=% g.t. A1=%',errcod,A0,A1;
    END IF;
    IF (A1-A0)>1.001*dw*per THEN 
        gaux := ST_Buffer(g1,-dw);  -- closing operation.
        A0 = ST_Area(gaux);         -- changed area
        per := ST_Perimeter(gaux);  -- changed
        errcod:=errcod + 0.1;       -- Warning3
    END IF;
    C := 2.0*dw;
    b := -(A1-A0)/C+C;
    delta := b^2-4.0*A0;
    IF delta<0.0 AND round(delta,p_decplacesof_zero)<=0.0 THEN
           delta=0.0; -- for regular shapes like the square
           errcod:=errcod + 0.01;  -- Warning2
    END IF;
    IF delta<0.0 THEN
        L_estim := NULL; 
        H_estim := NULL;
        errcod:=errcod+100;        -- ERROR3
    ELSE
        L_estim := (-b + sqrt(delta))/2.0; 
        H_estim := (-b - sqrt(delta))/2.0;
    END IF;
    IF abs(A0-L_estim*H_estim)>0.001 THEN 
        errcod:=errcod + 0.001;    -- Warning1
    END IF;
    ret := array[L_estim,H_estim,a0,per,dw,errcod];
    return ret;
  END
$f$ LANGUAGE plpgsql IMMUTABLE;

-- Falta gerar simplify, senão, se a razão de st_perimeter/sqrt(area) muito grande, descartar

DROP VIEW IF EXISTS vw03prepare_jurisdiction_shapemetrics;
CREATE VIEW vw03prepare_jurisdiction_shapemetrics AS
 SELECT osm_id, isolabel_ext, name, km2, side,  shape_descr[1] as "L_estim",  shape_descr[2] as "H_estim",  
       round( (abs( shape_descr[1] -  shape_descr[2] )/0.000012)/sqrt(km2) )/1000 as fator_alongamento
       -- fator menor que 2 cabe num quadrado, portanto não precisa indexar, maior requer retangulo longo
 FROM (
   SELECT osm_id, isolabel_ext, name,
          round(area_m/1000000.0) as area_km2,  round( SQRT(area_m)/1000.0, 1) as side_estim_km,
          shapedescr_sizes( ST_SimplifyPreserveTopology(geom,sqrt(area_sr)/100),   6,  50) as shape_descr
    FROM (
        SELECT *, st_area(geom,true) area_m, st_area(geom) area_sr
        FROM optim.vw01full_jurisdiction_geom
      ) t0
 ) t1
 WHERE shape_descr[6]=0 -- no error
;

----------------


SELECT * 
FROM  vw03prepare_jurisdiction_shapemetrics 
WHERE isolabel_ext like 'CO-%-%'
ORDER BY fator_alongamento;

-- cidade com buraco, BR-SP-AmericoCampos
-- cidade com ilhas, Angra e BR-MA-Cururupu
-- cidade cumprida e tripla, CO-SAN-Bolivar
-- ilha cumprida

SELECT percentile_disc( array[0.2, 0.5, 0.8] ) WITHIN GROUP ( ORDER BY side_km ) as pctl_km,
       percentile_disc( array[0.2, 0.5, 0.8] ) WITHIN GROUP ( ORDER BY side_sr ) as pctl_sr
FROM (
   SELECT round(area_m/1000000.0) as km2, round(sqrt(area_m)/1000) as side_km, sqrt(area_sr) as side_sr         
   FROM (
     SELECT *, st_area(geom,true) area_m, st_area(geom) area_sr
     FROM optim.vw01full_jurisdiction_geom
     WHERE isolabel_ext LIKE 'CO-%-%'
   ) t0
) t1;
--  {11,17,29} | {0.09622716322512577,0.1512119661828048,0.2609566307659378}  -- 0.10 , 0.15 , 0.26


SELECT percentile_disc( array[0.2, 0.5, 0.8] ) WITHIN GROUP ( ORDER BY side ) as pctl_side_km,
       percentile_disc( array[0.2, 0.5, 0.8] ) WITHIN GROUP ( ORDER BY fator_alongamento ) as pctl_fator_alongamento
FROM vw03prepare_jurisdiction_shapemetrics
WHERE isolabel_ext LIKE 'CO-%-%';
--  {10.7,16.7,28.8} | {1.157,1.567,2.034} 500
--  {10.7,16.7,28.8} | {1.085,1.458,1.915} 100
 {10.7,17.1,29.1} | {0.739,1.092,1.514}

--  {10.7,16.7,28.8} | {1.177,1.58,2.074}  1500
--    {10.7,17.1,29.1} | {0.739,1.092,1.514}


```

Ver lix em base teste do QGIS

