Ver também https://github.com/osm-codes/CO_new/wiki/Testes-com-a-grade

## 
Os _path_ não terminados em _.json_ exibem o retorno da api sobre um mapa de fundo, utilizando leaflet:
- encode: `https://osm.codes/geo:lat,lng(;u=meters)?(.json)?`
  
  p. ex.: https://osm.codes/geo:5.5,-71.5;u=1000 (view leaflet) ou https://osm.codes/geo:5.5,-71.5;u=1000.json 
- grid:  `https://osm.codes/geo:lat,lng(;u=meters)?(.json)?/grid`

  p. ex.: https://osm.codes/geo:5.5,-71.5;u=100000/grid (view leaflet) ou https://osm.codes/geo:5.5,-71.5;u=100000.json/grid
- decode: `https://osm.codes/<Colombia-OSMcode>(.json)?`

  p. ex.: https://osm.codes/dD2 ou https://osm.codes/dD2.json
- jurisdição: `https://osm.codes/geo:iso_ext:<isolabel_ext>?(.json)`

  p. ex.: https://osm.codes/geo:iso_ext:CO-ANT-Medellin ou https://osm.codes/geo:iso_ext:CO-ANT-Medellin.json. Ver [correspondecia entre o nome do município e isolabel_ext](https://github.com/osm-codes/CO_new/wiki/Correspondecia-entre-nome-do-municipio-e-isolabel_ext).

## Interface com leaflet
A interface no endereço https://osm.codes/view possui caixas para:
- encode: p. ex.: clicar na área da Colômbia ou digitar lat,lng na caixa de encode (precisão pode ser variada no select. Células filhas são retornadas se checkbox estiver marcado);
- grade:  p. ex.: marcar checkbox + clicar na área da Colômbia (precisão pode ser variada no select);
- decode: p. ex.: digitar código na caixa de decode (p. ex.: D);
- jurisdição: p. ex.: digitar código na caixa de jurisdição (p. ex.: CO-ANT-Medellin). Ver [correspondecia entre o nome do município e isolabel_ext](https://github.com/osm-codes/CO_new/wiki/Correspondecia-entre-nome-do-municipio-e-isolabel_ext).

## Criação da base de dados
```sh
pushd /var/gits/_osmc/CO_new  ; git pull ; popd
pushd /var/gits/_a4a/pg_pubLib-v1  ; git pull ; popd
psql postgres://postgres@localhost -c "CREATE DATABASE dl20t_osmcodes;"

psql postgres://postgres@localhost/dl20t_osmcodes < /var/gits/_a4a/pg_pubLib-v1/src/pubLib00-general.sql
psql postgres://postgres@localhost/dl20t_osmcodes < /var/gits/_a4a/pg_pubLib-v1/src/pubLib01-array.sql
psql postgres://postgres@localhost/dl20t_osmcodes < /var/gits/_a4a/pg_pubLib-v1/src/pubLib02-string.sql
psql postgres://postgres@localhost/dl20t_osmcodes < /var/gits/_a4a/pg_pubLib-v1/src/pubLib03-admin.sql
psql postgres://postgres@localhost/dl20t_osmcodes < /var/gits/_a4a/pg_pubLib-v1/src/pubLib03-json.sql
psql postgres://postgres@localhost/dl20t_osmcodes < /var/gits/_a4a/pg_pubLib-v1/src/pubLib04-aggregate.sql
psql postgres://postgres@localhost/dl20t_osmcodes < /var/gits/_a4a/pg_pubLib-v1/src/pubLib05pgis-extraSRID.sql
psql postgres://postgres@localhost/dl20t_osmcodes < /var/gits/_a4a/pg_pubLib-v1/src/pubLib05hcode-encdec.sql
psql postgres://postgres@localhost/dl20t_osmcodes < /var/gits/_a4a/pg_pubLib-v1/src/pubLib06pgis-geoJSON.sql

psql postgres://postgres@localhost/dl20t_osmcodes < /var/gits/_osmc/CO_new/src/gridLib.sql

```
## Postgrest

```
sudo docker run --rm --net=host -p 3120:3120 \
  -e PGRST_DB_URI="postgres://postgres@localhost/dl20t_osmcodco" \
  -e PGRST_DB_ANON_ROLE="postgres" \
  -e PGRST_DB_SCHEMA="libgrid_co" \
  -e PGRST_SERVER_PORT=3120 \
  postgrest/postgrest

ou no docker docker-compose.yml:

pgrestDL20:
image: postgrest/postgrest:latest
restart: unless-stopped
network_mode: host
environment:
  - RACK_ENV=production
  - PGRST_DB_URI=postgres://postgres@localhost/dl20t_osmcodco
  - PGRST_DB_ANON_ROLE=postgres
  - PGRST_DB_SCHEMA=libgrid_co
  - PGRST_SERVER_PORT=3120
```



## Testes substituição

A tabela a seguir relaciona _isolabel_ext_ com as menores células que cobrem a area do municipio. À essas células é associada uma letra: C (centro), O (oeste), E (leste), N (norte).

```sql
CREATE TABLE libgrid_co.de_para (
  isolabel_ext text NOT NULL,
  subprefix text,
  prefix text NOT NULL,
  subcells text[],
  geom geometry
);

INSERT INTO libgrid_co.de_para(isolabel_ext,subprefix,prefix,subcells,geom) VALUES
('CO-ANT-Itagui'  ,'C','8UR',null,null),
('CO-ANT-Itagui'  ,'O','8UQ',null,null),
('CO-ANT-Medellin','C','8U' ,null,null),
('CO-ANT-Medellin','E','9J' ,null,null),
('CO-ANT-Medellin','N','8V' ,null,null),
('CO-DC-Bogota'   ,'C','H'  ,null,null),
('CO-BOY-Busbanza','C','B57','{H,G,C,B}'::text[],null),
('CO-BOY-Busbanza','C','B5L','{J,5,7,4,6,1,3,0,2}'::text[],null),
('CO-BOY-Busbanza','C','B55','{X,Z,W,Y,V}'::text[],null),
('CO-BOY-Busbanza','C','B5J','{P,R,N,Q,K}'::text[],null)
;
```
A geometria foi populada com, por exemplo:

```sql
UPDATE libgrid_co.de_para
SET geom =
(
    SELECT ST_Intersection(
        (str_ggeohash_draw_cell_bybox(libgrid_co.osmcode_decode_xybox('H'),true,9377)),
        (SELECT geom
        FROM ingest.vw01full_jurisdiction_geom g
        WHERE lower(g.isolabel_ext) = lower('CO-DC-Bogota') AND jurisd_base_id = 170)
    )
)
WHERE prefix= 'H' AND isolabel_ext = 'CO-DC-Bogota'
;
```

## Exemplos
Testes:
interface com searchbox: https://osm.codes/view/

json
- encode:
  - https://osm.codes/geo:6.1,-75.6.json
  - https://osm.codes/geo:6.1,-75.6;u=145.json
  - https://osm.codes/geo:6.1,-75.6;u=1000000.json/grid

- decode:
  - https://osm.codes/CO-ANT-Itagui-O~UWCFR.json
  - https://osm.codes/CO-A-Itagui-O~UWCFR.json
  - https://osm.codes/CO-Itagui-O~UWCFR.json

  - https://osm.codes/CO-ANT-Itagui-C~JKRPV.json
  - https://osm.codes/CO-A-Itagui-C~JKRPV.json
  - https://osm.codes/CO-Itagui-C~JKRPV.json

  - https://osm.codes/CO-ANT-Itagui~JKRPV.json
  - https://osm.codes/CO-A-Itagui~JKRPV.json
  - https://osm.codes/CO-Itagui~JKRPV.json

  - *https://osm.codes/CO-Itagui-C.json (não é decodificado. decidir o que fazer em casos como o de CO-BOY-Busbanza-C que retornaria mais de 1 célula.)

- jurisdiction:
  - https://osm.codes/geo:iso_ext:CO-ANT-Itagui.json
  - https://osm.codes/geo:iso_ext:CO-A-Itagui.json
  - https://osm.codes/geo:iso_ext:CO-Itagui.json


in leaflet:
- encode
  - https://osm.codes/geo:6.1,-75.6
  - https://osm.codes/geo:6.1,-75.6;u=145
  - https://osm.codes/geo:6.1,-75.6;u=1000000/grid

- decode
  - https://osm.codes/CO-ANT-Itagui-O~UWCFR
  - https://osm.codes/CO-A-Itagui-O~UWCFR
  - https://osm.codes/CO-Itagui-O~UWCFR

  - https://osm.codes/CO-ANT-Itagui-C~JKRPV
  - https://osm.codes/CO-A-Itagui-C~JKRPV
  - https://osm.codes/CO-Itagui-C~JKRPV

  - https://osm.codes/CO-ANT-Itagui~JKRPV
  - https://osm.codes/CO-A-Itagui~JKRPV
  - https://osm.codes/CO-Itagui~JKRPV

- jurisdiction
  - https://osm.codes/geo:iso_ext:CO-ANT-Itagui
  - https://osm.codes/geo:iso_ext:CO-A-Itagui
  - https://osm.codes/geo:iso_ext:CO-Itagui

## incerteza
O parâmetro u=meters determina a quantidade de dígitos do geocode.
O valor de _u_ representa o raio de um círculo.

A função que faz a conversão entre metros e quantidade de digitos é: 
```sql
CREATE FUNCTION libgrid_co.uncertain_to_code_size(
  u int
) RETURNS int AS $f$
  -- GeoURI's uncertainty value "is the radius of the disk that represents uncertainty geometrically"
  SELECT CASE -- discretization by "snap to size-levels"
     WHEN u < 2      THEN 8
     WHEN u < 13     THEN 7
     WHEN u < 75     THEN 6
     WHEN u < 426    THEN 5
     WHEN u < 2410   THEN 4
     WHEN u < 13633  THEN 3
     WHEN u < 77121  THEN 2
     ELSE                 1
     END
$f$ LANGUAGE SQL IMMUTABLE;
```

Esses valores são o inteiro mais próximo da média entre os raios de círculos inscritos de uma célula no nível _a_ e a célula no nível _a-1_.
A tabela a seguir mostra os detalhes:

![Captura de tela de 2022-06-18 16-09-12](https://user-images.githubusercontent.com/41844788/174453032-d7b09ae8-d688-44a1-a7dc-2b7800299159.png)

Assim, se a quantidade de metros informada é maior que a média dos raios, a quantidade de dígitos é dada pela quantidade de dígitos da célula no nível menor. Caso contrário, é dada pela quantidade de dígitos da célula no nível maior.