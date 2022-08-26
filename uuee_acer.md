Ver na dl03t_main.


```
DROP TABLE tmp_orig.uuee_acer;
CREATE TABLE tmp_orig.uuee_acer
(
    mpio_nombre text,
    mpio integer,
    nombre text,
    direccion text,
    fuente text,
    cod_acer_u bigint,
    lati_geo double precision,
    long_geo double precision,
    actividad text,
    id_estable bigint,
    idpk integer,
    acer integer,
    geocodigo text
);

\COPY tmp_orig.uuee_acer(mpio_nombre,mpio,nombre,direccion,fuente,cod_acer_u,lati_geo,long_geo,actividad,id_estable,idpk,acer,geocodigo) FROM '/home/claiton/uuee_acer.csv' DELIMITER ',' CSV HEADER;

CREATE VIEW tmp_orig.uuee_acer_code AS
SELECT t.*, 'http://osm.codes/CO~' || osmcode_absolute AS osmcode_absolute_link, 'http://osm.codes/' || osmcode_short AS osmcode_short_link
FROM
(
    SELECT r.*, s.j->'features'->'properties'->>'code' AS osmcode_absolute, s.j->'features'->'properties'->>'short_code' AS osmcode_short
    FROM tmp_orig.uuee_acer r,
    LATERAL (SELECT api.osmcode_encode('geo:'||r.lati_geo||','||r.long_geo||';u=0') AS j ) s
) t
;

\COPY (SELECT * FROM tmp_orig.uuee_acer_code ) to '/home/claiton/uuee_acer_code.csv' DELIMITER ',' CSV HEADER;

```