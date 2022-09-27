
```sql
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

SELECT DISTINCT code, baseh_to_vbit(code,16) AS codebits
      FROM regexp_split_to_table('A0G,A1G,A4G,A5G,D',',') code
      
      
-- geometrias no srid original
CREATE table  teste.celulasbasesridoriginal2 AS
SELECT *
FROM libosmcodes.osmcode_decode_table('A0G,A1G,A4G,A5G,D','BR',18,false)
;

-- geometrias em 4326
CREATE or replace VIEW teste.celulasbasetransformada AS
SELECT *
FROM libosmcodes.osmcode_decode_table('A0G,A1G,A4G,A5G,D','BR',18,true)
;
```