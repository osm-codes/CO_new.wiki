## Considerando apenas parte continental:

Imagem mostrando grid, com células que compõem a cobertura em 512 kim sendo destacadas.
A referencia do canto inferior esquerdo é 4200000,970000:

![co_grid](https://user-images.githubusercontent.com/41844788/227605443-475432f8-7090-4f2c-99d5-b8fb4017509b.png)


Imagem mostrando a cobertura L0 exibindo o código da célula em base16h. A ordem atribuída foi de cima para baixo e da esquerda para direita:

![co_grid2](https://user-images.githubusercontent.com/41844788/227605467-0c89ced2-6aa2-4ec9-a9dd-72a36d8e51f1.png)

Imagem mostrando as distâncias mínimas e aproximadas entre a jurisdição e os lados mais externos das células que compõem a cobertura:

![co_grid3](https://user-images.githubusercontent.com/41844788/227605486-57af75e0-3069-4b64-8fd9-df958956bde9.png)


O código utilizado para gerar _view_ foi:

```sql
DROP SCHEMA IF EXISTS newgridco CASCADE;
CREATE SCHEMA newgridco;

DROP VIEW newgridco.jurisd;
CREATE VIEW newgridco.jurisd AS
SELECT *
FROM optim.vw01full_jurisdiction_geom g
WHERE isolabel_ext = 'CO'
;

-- matriz retangular com 3 colunas e 4 linhas.
-- referencia: canto inferior esquerdo,
-- nível: l0 524288 metros
DROP VIEW IF EXISTS newgridco.grid_co CASCADE;
CREATE VIEW newgridco.grid_co AS
  SELECT lpad((j*10+i)::text,2,'0') AS ij,
         (j*10+i) AS ij_int,
        osmc.ij_to_geom(i,j,4200000,970000,524288,9377) as geom
  FROM generate_series(0,3) as j, generate_series(0,2) as i
;

DROP VIEW IF EXISTS newgridco.L0cover_cell512km_new;
CREATE VIEW newgridco.L0cover_cell512km_new AS
SELECT gid,
       ij,
       ij_int,
       lower(vbit_to_baseh(gid::bit(4),16,0)) AS base16h,
       geom
FROM
(
  SELECT ROW_NUMBER() OVER(ORDER BY ij_int/10 DESC, ij_int%10 ASC) as gid,
         ij,
         ij_int,
         geom
  FROM newgridco.grid_co
  WHERE ST_Intersects(geom, (SELECT ST_Transform(geom,9377) FROM newgridco.jurisd WHERE isolabel_ext='CO') )
) r
;
```

As imagens foram geradas a partir do software QGIS. Este [pequeno guia](https://github.com/digital-guard/preserv/blob/main/docs/pt/postgis.md) mostra como visualizar no QGIS um POSTGIS remoto. O _schema_ utilizado para gerar essa nova cobertura foi `newgridco` na base `dl03t_main`.


Issues e wiki's relacionadas ao assunto:

- https://github.com/osm-codes/CO_new/wiki/Estudo-sobre-nova-cobertura
- https://github.com/osm-codes/CO_new/issues/6

- https://github.com/osm-codes/CO_new/issues/21

## Considerando ilhas + parte continental:

Imagem mostrando grid, com células que compõem a cobertura em 512 kim sendo destacadas.
A referencia do canto inferior esquerdo é 3700000,970000:

![n1](https://user-images.githubusercontent.com/41844788/228027383-1935e8cd-1f54-405a-bc80-b4b69c05595b.png)

Imagem mostrando a cobertura L0 exibindo o código da célula em base16h. A ordem atribuída foi de cima para baixo e da esquerda para direita:

![n2](https://user-images.githubusercontent.com/41844788/228027475-27792928-8eb8-438e-84de-a70cc3f875af.png)


Imagem mostrando as distâncias mínimas e aproximadas entre a jurisdição e os lados mais externos das células que compõem a cobertura:

![n3](https://user-images.githubusercontent.com/41844788/228027530-64675357-7f6c-49a9-8434-0973a4601a75.png)

O código utilizado para gerar _view_ foi:

```sql
-- matriz retangular com 4 colunas e 5 linhas.
-- referencia: canto inferior esquerdo,
-- nível: l0 262144 metros
DROP VIEW IF EXISTS newgridco.ilha_grid_co CASCADE;
CREATE VIEW newgridco.ilha_grid_co AS
  SELECT lpad((j*10+i)::text,2,'0') AS ij,
         (j*10+i) AS ij_int,
        osmc.ij_to_geom(i,j,3700000,970000,524288,9377) as geom
  FROM generate_series(0,4) as j, generate_series(0,3) as i
;

DROP VIEW IF EXISTS newgridco.ilha_L0cover_cell512km_new;
CREATE VIEW newgridco.ilha_L0cover_cell512km_new AS
SELECT gid-1 AS gid,
       ij,
       ij_int,
       lower(vbit_to_baseh((gid-1)::bit(4),16,0)) AS base16h,
       geom
FROM
(
  SELECT ROW_NUMBER() OVER(ORDER BY ij_int/10 DESC, ij_int%10 ASC) as gid,
         ij,
         ij_int,
         geom
  FROM newgridco.ilha_grid_co
  WHERE ST_Intersects(geom, (SELECT ST_Transform(geom,9377) FROM newgridco.jurisd WHERE isolabel_ext='CO') )
) r
;
```

## Curva-Z

Atribuição de códigos de baixo pra cima e da esquerda para direita. Ainda, usando [curva-Z](https://en.wikipedia.org/wiki/Z-order_curve) dentro do possível.

![n2_zorder](https://user-images.githubusercontent.com/41844788/228060636-db7766cb-d39f-451f-a99f-d569333ee679.png)

Referencia para ordenação:

![WhatsApp Image 2023-03-27 at 19 24 26](https://user-images.githubusercontent.com/41844788/228060660-fd33c8b5-1507-4f93-b3a4-5f51bcdc4d28.jpeg)

SQL para gerar:

```sql
DROP VIEW IF EXISTS newgridco.ilha_L0cover_cell512km_new;
CREATE VIEW newgridco.ilha_L0cover_cell512km_new AS
SELECT gid-1 AS gid,
       ij,
       ij_int,
       x,
       y AS base16h,
       -- lower(vbit_to_baseh((gid-1)::bit(4),16,0)) AS base16h,
       geom
FROM
(
  SELECT ROW_NUMBER() OVER(ORDER BY ij_int/10 ASC, ij_int%10 ASC) as gid,
         ij,
         ij_int,
         geom
  FROM newgridco.ilha_grid_co
  WHERE ST_Intersects(geom, (SELECT ST_Transform(geom,9377) FROM newgridco.jurisd WHERE isolabel_ext='CO') )
) r
LEFT JOIN
(SELECT * FROM unnest(
array['02','03','10','11','12','13','20','21','22','23','30','31','32','40','41'],
array['8','a','1','3','9','b','4','6','c','e','5','7','d','0','2']
)) t(x,y)
ON t.x = r.ij
;
```


## Curva-Z + EEZ

Atribuição de códigos de baixo pra cima e da esquerda para direita. Ainda, usando [curva-Z](https://en.wikipedia.org/wiki/Z-order_curve) dentro do possível e considerando a zona econômica exclusiva.


![n2_zorder_eez](https://user-images.githubusercontent.com/41844788/228346926-4e5f528f-36e8-46ee-b72c-28ea8342829f.png)

Versão destacando a cobertura continental:

![n2_zorder_eez_](https://user-images.githubusercontent.com/41844788/228355864-2d5a8918-9f28-48ae-a49b-284f35b06d6f.png)


Passos usados pra gerar:

Query para https://overpass-turbo.eu/

```
//BBOX - ZEEs da Colômbia
[out:json][timeout:25];
(
  rel[boundary=maritime][border_type=eez]["name" ~ "Colombia|Brasil|Uruguay|Argentina|Chile|Perú|Ecuador"]({{bbox}});
);
out body;
>;
out skel qt;
```


```sh
sudo docker run --rm --network host -v /tmp/sandbox:/tmp osgeo/gdal ogr2ogr  -overwrite -lco GEOMETRY_NAME=geometry -lco LAUNDER=NO -f "PostgreSQL" PG:" dbname='dl03t_main' host='localhost' port='5432' user='postgres' " /tmp/export123.geojson
```

```sql
INSERT INTO optim.jurisdiction_eez(osm_id,isolabel_ext,geom)
SELECT split_part(id,'/',2)::bigint AS osm_id,
      CASE id
      WHEN 'relation/5748044' THEN 'BR'
      WHEN 'relation/2083719' THEN 'CO'
      WHEN 'relation/3969510' THEN 'CL'
      WHEN 'relation/7751575' THEN 'EC'
      WHEN 'relation/5748123' THEN 'CO/JM'
      END AS isolabel_ext,
      geometry AS geom
FROM export123
;

CREATE VIEW newgridco.jurisd_eez AS
SELECT *
FROM optim.jurisdiction_eez g
WHERE isolabel_ext IN ('CO','CO/JM')
;

DROP VIEW IF EXISTS newgridco.ilha_eez_grid_co CASCADE;
CREATE VIEW newgridco.ilha_eez_grid_co AS
  SELECT lpad((j*10+i)::text,2,'0') AS ij,
         (j*10+i) AS ij_int,
        osmc.ij_to_geom(i,j,3678500,970000,524288,9377) as geom
  FROM generate_series(0,4) as j, generate_series(0,3) as i
;


DROP VIEW IF EXISTS newgridco.ilha_eez_L0cover_cell512km_new;
CREATE VIEW newgridco.ilha_eez_L0cover_cell512km_new AS
SELECT gid-1 AS gid,
       ij,
       ij_int,
       x,
       y AS base16h,
       -- lower(vbit_to_baseh((gid-1)::bit(4),16,0)) AS base16h,
       geom
FROM
(
  SELECT ROW_NUMBER() OVER(ORDER BY ij_int/10 ASC, ij_int%10 ASC) as gid,
         ij,
         ij_int,
         geom
  FROM newgridco.ilha_eez_grid_co
  WHERE ST_Intersects(geom, (SELECT ST_Transform(geom,9377) FROM newgridco.jurisd WHERE isolabel_ext='CO') ) OR
        ST_Intersects(geom, (SELECT ST_UNION(ST_Transform(geom,9377)) FROM newgridco.jurisd_eez WHERE isolabel_ext IN ('CO','CO/JM')  )  )
) r
LEFT JOIN
(SELECT * FROM unnest(
array['02','03','10','11','12','13','20','21','22','23','30','31','32','40','41','42'],
array['8','a','1','3','9','b','4','6','c','e','5','7','d','0','2','f']
)) t(x,y)
ON t.x = r.ij
;
```