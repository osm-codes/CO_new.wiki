
```sql
-- função que decodifica uma lista de ggeohash
-- p_translate=TRUE transforma a geometria da célula para srid=4326
CREATE or replace FUNCTION libosmcodes.osmcode_decode_table(
   p_code      text,
   p_iso       text,
   p_base      int     DEFAULT 32,
   p_translate boolean DEFAULT false
) RETURNS table (gid int, code text, geom geometry) AS $f$
  SELECT (ROW_NUMBER() OVER())::int AS gid, c.code, CASE WHEN p_translate THEN ST_Transform(v.geom,4326) ELSE v.geom END AS geom 
  FROM
  (
    SELECT DISTINCT upper(p_iso) AS upper_p_iso, code, code18, baseh_to_vbit(code,CASE WHEN p_base IN (16,17,18) THEN 16 ELSE 32 END) AS codebits
    FROM /*regexp_split_to_table(upper(p_code),',') code*/
    (
      SELECT code AS code18,
      CASE
        WHEN p_base = 18
        THEN
        (
          ('{"0": "00", "1": "01", "2": "02", "3": "03", "4": "04", "5": "05", "6": "06", "7": "07",
              "8": "08", "9": "09", "A": "0A", "B": "0B", "C": "0C", "D": "0D", "E": "0E", "F": "0F",
              "g": "10", "h": "11", "j": "12", "k": "13", "l": "14", "m": "15", "n": "16", "p": "17",
              "q": "18", "r": "19", "s": "1A", "t": "1B", "v": "1C", "z": "1D"}'::jsonb)->>(substring(code,1,1))
              || upper(substring(code,2))
        )
        ELSE upper(code)
      END AS code
          FROM regexp_split_to_table(p_code,',') code
    ) u
  ) c,
  LATERAL
  (
    SELECT str_ggeohash_draw_cell_bybox(
              str_ggeohash_decode_box2(
                CASE
                WHEN p_base IN (16,17,18) THEN substring(codebits from 9) -- 8 bits base16h
                ELSE                           substring(codebits from 6) -- 5 bits base16h
                END
              ,bbox, CASE WHEN upper_p_iso='EC' THEN TRUE ELSE FALSE END)
          ,false,ST_SRID(geom)
          ) AS geom
    FROM libosmcodes.coverage
    WHERE
      -- cobertura nacional apenas
      ( (id::bit(64))::bit(10) = ((('{"CO":170, "BR":76, "UY":858, "EC":218}'::jsonb)->(upper_p_iso))::int)::bit(10) )
      AND ( (id::bit(64)<<24)::bit(2) ) = 0::bit(2)
      -- prefixo conforme base
      AND
      (
          CASE
          WHEN p_base IN (16,17,18)
          THEN ( ( (id::bit(64)<<27)::bit(8) # codebits::bit(8) ) = 0::bit(8) ) -- 2 dígitos base16h
          ELSE ( ( (id::bit(64)<<30)::bit(5) # codebits::bit(5) ) = 0::bit(5) ) -- 1 dígito  base32
          END
      )
  ) v
$f$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION libosmcodes.osmcode_decode_table(text,text,int,boolean)
  IS 'Decodes list of geocodes.'
;
      
-- geometrias no srid original
CREATE TABLE teste.celulassridoriginal AS
SELECT *
FROM libosmcodes.osmcode_decode_table('A0G,A1G,A4G,A5G,D','BR',18,false)
;

-- geometrias em 4326
CREATE or replace VIEW teste.celulassrid4326 AS
SELECT *
FROM libosmcodes.osmcode_decode_table('A0G,A1G,A4G,A5G,D','BR',18,true)
;

```

## Exemplo para stackoverflow:

```sql

CREATE TABLE teste.exemplo_srid_original (
    gid integer,
    code text,
    geom geometry
);
INSERT INTO teste.exemplo_srid_original (gid, code, geom) VALUES
(1,'0A0G','0103000020D3860E000100000005000000000000005E5B524100000000ABD46041000000005E5B524100000000AB146141000000005E5B534100000000AB146141000000005E5B534100000000ABD46041000000005E5B524100000000ABD46041'),
(2,'0A1G','0103000020D3860E000100000005000000000000005E5B534100000000ABD46041000000005E5B534100000000AB146141000000005E5B544100000000AB146141000000005E5B544100000000ABD46041000000005E5B534100000000ABD46041'),
(3,'0A4G','0103000020D3860E000100000005000000000000005E5B544100000000ABD46041000000005E5B544100000000AB146141000000005E5B554100000000AB146141000000005E5B554100000000ABD46041000000005E5B544100000000ABD46041'),
(4,'0A5G','0103000020D3860E000100000005000000000000005E5B554100000000ABD46041000000005E5B554100000000AB146141000000005E5B564100000000AB146141000000005E5B564100000000ABD46041000000005E5B554100000000ABD46041'),
(5,'0D','0103000020D3860E000100000005000000000000005E5B52410000000056A95D41000000005E5B524100000000ABD46041000000005E5B564100000000ABD46041000000005E5B56410000000056A95D41000000005E5B52410000000056A95D41');

CREATE VIEW teste.exemplo_st_transformada AS
SELECT gid, code, ST_Transform(geom,4326) AS geom
FROM teste.exemplo_srid_original
;

SELECT * FROM teste.exemplo_st_transformada;

 gid | code |                                                                                                geom                                                                                                
-----+------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
   1 | 0A0G | 0103000020E610000001000000050000002A7E70DF4FE94BC0E5BD74AC048436C04DF8D49141E84BC063B2626E0F5535C07FE9509523A44AC012BECCFC3E5635C0603AE8ABB8A34AC0948FACB4368536C02A7E70DF4FE94BC0E5BD74AC048436C0
   2 | 0A1G | 0103000020E61000000100000005000000603AE8ABB8A34AC0948FACB4368536C07FE9509523A44AC012BECCFC3E5635C029C42773096049C0C60EF804F55135C05F3C3E60255E49C0FFC92BC9E38036C0603AE8ABB8A34AC0948FACB4368536C0
   3 | 0A4G | 0103000020E610000001000000050000005F3C3E60255E49C0FFC92BC9E38036C029C42773096049C0C60EF804F55135C027A26EC2001C48C03EDFCEFE314835C00DCD2EC3A31848C00A685E6B0C7736C05F3C3E60255E49C0FFC92BC9E38036C0
   4 | 0A5G | 0103000020E610000001000000050000000DCD2EC3A31848C00A685E6B0C7736C027A26EC2001C48C03EDFCEFE314835C01590D71517D846C0FC697CFAF63835C0FD67F99641D346C0FE4E06C1B16736C00DCD2EC3A31848C00A685E6B0C7736C0
   5 | 0D   | 0103000020E61000000100000005000000C515C21C1EF24BC07FC9C210381A40C02A7E70DF4FE94BC0E5BD74AC048436C0FD67F99641D346C0FE4E06C1B16736C05D2238A8F1AA46C0134BDE4ECA0A40C0C515C21C1EF24BC07FC9C210381A40C0
(5 rows)

```