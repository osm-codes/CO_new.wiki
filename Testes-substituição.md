
Função que retorna o geocódigo, com precisão _code_size_, de _npoints_ pseudo aleatórios dentro de um circulo de centro _lat,lon_ e raio _radius_.

```sql
CREATE or replace FUNCTION libgrid_co.generate(
  lat       float,
  lon       float,
  code_size int DEFAULT 7,
  radius    int DEFAULT 1000,
  npoints   int DEFAULT 10
) RETURNS TABLE(id int, reference text, geocode text, geom geometry) AS $f$

WITH a AS
(
    SELECT geojson->'features'->'properties'->>'code' AS geocode
    FROM ( SELECT libgrid_co.osmcode_encode2(lat,lon,code_size,false) AS geojson    ) t
)
SELECT row_number() OVER() AS id, (SELECT geocode FROM a) AS reference, geojson->'features'->'properties'->>'code' AS geocode, geom
FROM
(
    SELECT libgrid_co.osmcode_encode2_ptgeom(geom,code_size) AS geojson, geom 
    FROM
    (
        SELECT
        (
            ST_Dump
            (
                ST_GeneratePoints
                (
                    geometry(
                    ST_Buffer
                    (
                        geography(
                        ST_SetSRID
                        (
                            ST_MakePoint(lon,lat),4326
                        )
                        ),
                        radius)
                    ),
                    npoints
                )
            )
        ).geom
    ) t(geom)
) r
ORDER BY geocode
$f$ LANGUAGE SQL IMMUTABLE
;
```


## Santiago de Cali
https://www.openstreetmap.org/relation/1320707

Centro: 3.4284331947489153,-76.51084899902345 (GF4SPSG4)

Raio: 5,5 km


```sql
SELECT libgrid_co.generate(3.4284331947489153,-76.51084899902345,8,5500,1000);

                                  generate                                   
-----------------------------------------------------------------------------
 (143,GF4SPSG4,GDGYBQXQ,0101000020E61000008608C4778C2053C0D820EAAD170B0B40)
 (567,GF4SPSG4,GDGYCJN5,0101000020E610000047D6B170712053C07A5A5A0D93090B40)
 (669,GF4SPSG4,GDGZ28K5,0101000020E610000066390DDA852053C0C1B8952BAB100B40)
 (786,GF4SPSG4,GDGZ2JJQ,0101000020E610000009BA9CB1992053C02A76D60416130B40)
 (868,GF4SPSG4,GF6CLB2X,0101000020E610000023D52989F01F53C0A476F8B268CE0B40)
 (676,GF4SPSG4,GF6CP99Q,0101000020E6100000454793CA871F53C07A2CF0006FCA0B40)
 (643,GF4SPSG4,GF7029G1,0101000020E6100000D7C429D3601F53C0C1B65CBC4DBC0B40)
 (12,GF4SPSG4,GF702J6Z,0101000020E6100000A287D9C9721F53C077CA41A0E5BD0B40)

...

```

```sql
SELECT substring(geocode,1,3)
FROM libgrid_co.generate(3.4284331947489153,-76.51084899902345,8,5500,1000)
GROUP BY 1;

 substring 
-----------
 GF4
 GF6
 GF5
 GDH
 GDG
 GF7
(6 rows)
```

```sql
SELECT substring(geocode,1,2)
FROM libgrid_co.generate(3.4284331947489153,-76.51084899902345,8,5500,1000)
GROUP BY 1;

 substring 
-----------
 GF
 GD
(2 rows)
```

```sql
CREATE VIEW cali AS
SELECT *
FROM libgrid_co.generate(3.4284331947489153,-76.51084899902345,8,5500,1000);
```

Exemplo(?):
```
GF7029G1: CO-VAC-Cali-N~7029G1 (CO-VAC-Cali~F7029G1)
GDGZ28K5: CO-VAC-Cali-S~GZ28K5 (CO-VAC-Cali~DGZ28K5)
```
![Captura de tela de 2022-06-10 10-25-10](https://user-images.githubusercontent.com/41844788/173077211-56ef04a0-4dc4-4362-989a-add5bfee4a98.png)
![Captura de tela de 2022-06-10 10-23-20](https://user-images.githubusercontent.com/41844788/173077220-b84ee22e-9fd8-45d7-a5e7-9d7c2ec002fd.png)



## Florencia
https://www.openstreetmap.org/relation/4079004

Centro: 1.6196239272149426,-75.61107516288759 (NVNBLYCY)

Raio: 3 km


```sql
SELECT libgrid_co.generate(1.6196239272149426,-75.61107516288759,8,3000,1000);

                                  generate                                   
-----------------------------------------------------------------------------
 (932,NVNBLYCY,NUYZZ94Y,0101000020E6100000C776ADE3B2E652C05770C7A037D0F93F)
 (154,NVNBLYCY,NUYZZVT7,0101000020E6100000BAEADD90A6E652C0C8D0BE7E73D5F93F)
 (502,NVNBLYCY,NUZKB8VV,0101000020E6100000D33A127C89E652C07FC390050D84F93F)
 (585,NVNBLYCY,NUZKC3Z6,0101000020E61000006AA42E6B6BE652C0B5099DF72585F93F)
 (349,NVNBLYCY,NVNHQ4QN,0101000020E61000001F776945E8E652C087CF91616E56FA3F)
 (462,NVNBLYCY,NVNHQGG1,0101000020E6100000DCECCDE3D0E652C00306F798D456FA3F)
 (773,NVNBLYCY,NVP0079P,0101000020E6100000F324C9CF98E652C0F6459495B9DCF93F)
 (869,NVNBLYCY,NVP00X6Y,0101000020E6100000657036528DE652C0E399297322E1F93F)
...
```

```sql
SELECT substring(geocode,1,3)
FROM libgrid_co.generate(1.6196239272149426,-75.61107516288759,8,3000,1000)
GROUP BY 1;
 substring 
-----------
 NVN
 NUY
 NVP
 NUZ
(4 rows)

```

```sql
CREATE VIEW florencia AS
SELECT *
FROM libgrid_co.generate(1.6196239272149426,-75.61107516288759,8,3000,1000);
```

Exemplo(?):
```
NUYZZ94Y: CO-CAU-Florencia-A~ZZ94Y
NUZKB8VV: CO-CAU-Florencia-B~KB8VV
NVNHQ4QN: CO-CAU-Florencia-C~HQ4QN
NVP00X6Y: CO-CAU-Florencia-D~00X6Y
```
![Captura de tela de 2022-06-10 10-50-33](https://user-images.githubusercontent.com/41844788/173080538-7d138c38-f8a3-43bd-ade3-e0d9bd6f2abe.png)
![Captura de tela de 2022-06-10 10-49-46](https://user-images.githubusercontent.com/41844788/173080544-d427dcab-0263-43b0-9b5d-eec9a746d130.png)

