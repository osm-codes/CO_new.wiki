Ver também https://github.com/osm-codes/CO_new/wiki/Testes-com-a-grade

## Teste retorno geojson
- encode: `https://osm.codes/co/e/\d+/geo:lat,lng`, p. ex.: https://osm.codes/co/e/1/geo:5.528510525692801,-71.54296875000001
- grade:  `https://osm.codes/co/x/\d+/geo:lat,lng`, p. ex.: https://osm.codes/co/x/1/geo:5.528510525692801,-71.54296875000001
- decode: `https://osm.codes/co/d/<Colombia-OSMcode>`, p. ex.: https://osm.codes/co/d/dD2
- jurisdição: `https://osm.codes/co/i/<isolabel_ext>`, p. ex.: https://osm.codes/co/i/CO-ANT-Medellin. Ver [correspondecia entre o nome do município e isolabel_ext](https://github.com/osm-codes/CO_new/wiki/Correspondecia-entre-nome-do-municipio-e-isolabel_ext).

## Visualização com leaflet
- encode: p. ex.: https://osm.codes/co + clicar na área da Colômbia ou digitar lat,lng na caixa de encode (precisão pode ser variada no select. Células filhas são retornadas se checkbox estiver marcado);
- grade:  p. ex.: https://osm.codes/co + marcar checkbox + clicar na área da Colômbia (precisão pode ser variada no select);
- decode: p. ex.: https://osm.codes/co + digitar código na caixa de decode (p. ex.: D);
- jurisdição: p. ex.: https://osm.codes/co + digitar código na caixa de jurisdição (p. ex.: CO-ANT-Medellin). Ver [correspondecia entre o nome do município e isolabel_ext](https://github.com/osm-codes/CO_new/wiki/Correspondecia-entre-nome-do-municipio-e-isolabel_ext).

## Criação da base de dados
```sh
pushd /var/gits/_osmc/CO_new  ; git pull ; popd
pushd /var/gits/_a4a/pg_pubLib-v1  ; git pull ; popd
psql postgres://postgres@localhost -c "CREATE DATABASE dl20t_osmcodco;"

psql postgres://postgres@localhost/dl20t_osmcodco < /var/gits/_a4a/pg_pubLib-v1/src/pubLib00-general.sql
psql postgres://postgres@localhost/dl20t_osmcodco < /var/gits/_a4a/pg_pubLib-v1/src/pubLib01-array.sql
psql postgres://postgres@localhost/dl20t_osmcodco < /var/gits/_a4a/pg_pubLib-v1/src/pubLib02-string.sql
psql postgres://postgres@localhost/dl20t_osmcodco < /var/gits/_a4a/pg_pubLib-v1/src/pubLib03-admin.sql
psql postgres://postgres@localhost/dl20t_osmcodco < /var/gits/_a4a/pg_pubLib-v1/src/pubLib03-json.sql
psql postgres://postgres@localhost/dl20t_osmcodco < /var/gits/_a4a/pg_pubLib-v1/src/pubLib04-aggregate.sql
psql postgres://postgres@localhost/dl20t_osmcodco < /var/gits/_a4a/pg_pubLib-v1/src/pubLib05pgis-extraSRID.sql
psql postgres://postgres@localhost/dl20t_osmcodco < /var/gits/_a4a/pg_pubLib-v1/src/pubLib05hcode-encdec.sql

pushd /var/gits/_dg/preserv/src/
make ini_ingest pg_db=dl20t_osmcodco
psql postgres://postgres@localhost/dl20t_osmcodco < /var/gits/_osmc/CO_new/src/gridLib.sql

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

Exemplos:

https://osm.codes/co/d/CO-ANT-Itagui-O~UWCFR

https://osm.codes/co/e/8/geo:6.175364224688503,-75.62044881284237

https://osm.codes/co/d/CO-ANT-Itagui-C~JKRPV

https://osm.codes/co/d/CO-ANT-Itagui~JKRPV

https://osm.codes/co/e/8/geo:6.172382573871503,-75.60507853981109


https://osm.codes/co/d/CO-ANT-Medellin-L~2RB

https://osm.codes/co/e/5/geo:6.206479805951123,-75.52442371845247

https://osm.codes/co/d/CO-ANT-Medellin-C~2RB (problema aqui. esse não deve ser decodificado, fora de Medellin. Testar se o centro da caixa está dentro da area informada na tabela de-para. Se estiver, decodifica, caso contrário, não decodifica.)

https://osm.codes/co/e/5/geo:6.203471999015692,-76.11631751060487

https://osm.codes/co/e/1/geo:6.278102116604305,-75.55435180664064

https://osm.codes/co/e/4/geo:6.278102116604305,-75.55435180664064
