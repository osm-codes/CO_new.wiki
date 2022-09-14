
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
    SELECT DISTINCT upper(p_iso) AS upper_p_iso, code, baseh_to_vbit(code,CASE WHEN p_base % 2 = 1 THEN p_base -1 ELSE p_base END) AS codebits
    FROM regexp_split_to_table(upper(p_code),',') code
  ) c,
  LATERAL
  (
    SELECT str_ggeohash_draw_cell_bybox(
              str_ggeohash_decode_box2(
                CASE
                WHEN p_base = 32
                THEN
                (
                  CASE
                  WHEN codebits::bit(5) = b'01111' AND upper_p_iso = 'BR' THEN substring(codebits from 11)
                  WHEN (codebits::bit(5) = b'00000' OR codebits::bit(5) = b'00001' OR codebits::bit(5) = b'01110') AND upper_p_iso = 'UY' THEN substring(codebits from 11)
                  ELSE substring(codebits from 6)
                  END
                )
                WHEN p_base = 16 OR p_base = 17
                THEN
                (
                  CASE
                  WHEN codebits::bit(4) = b'1111' OR upper_p_iso = 'CO' THEN substring(codebits from 9)
                  WHEN (codebits::bit(4) = b'0000' OR codebits::bit(4) = b'0001' OR codebits::bit(4) = b'1110') AND upper_p_iso = 'UY' THEN substring(codebits from 9)
                  ELSE substring(codebits from 5)
                  END
                )
                END
              ,bbox, CASE WHEN upper_p_iso='EC'  THEN TRUE ELSE FALSE END)
          ,false,ST_SRID(geom)
          ) AS geom
    FROM libosmcodes.coverage
    WHERE
      -- busca em coberturas nacionais
      ( (id::bit(64))::bit(10) = ((('{"CO":170, "BR":76, "UY":858, "EC":218}'::jsonb)->(upper_p_iso))::int)::bit(10) )
      AND ( (id::bit(64)<<24)::bit(2) ) = 0::bit(2)
      -- prefixo conforme país
      AND
      (
        CASE
        WHEN upper_p_iso = 'BR'
        -- Brasil usa 1 ou 2 dígitos na base32
        -- Brasil usa 1, 2 ou 3 dígitos na base16h
        -- Brasil usa recodificação
        THEN
        (
          CASE
          WHEN p_base = 16
          THEN
              (
                CASE
                WHEN codebits::bit(4) <> b'1111'
                THEN ( (id::bit(64)<<28)::bit(4) # codebits::bit(4) ) = 0::bit(4) -- 1 digito base16h
                ELSE ( (id::bit(64)<<28)::bit(9) # codebits::bit(9) ) = 0::bit(9) -- 2 dígitos base16h
                END
              )
          ELSE
              (
                CASE
                WHEN codebits::bit(5) <> b'01111'
                THEN ( (id::bit(64)<<27)::bit(5)  # codebits::bit(5)  ) = 0::bit(5)  -- 1 digito base32
                ELSE ( (id::bit(64)<<27)::bit(10) # codebits::bit(10) ) = 0::bit(10) -- 2 dígitos base32
                END
              )
          END
        )
        WHEN upper_p_iso = 'CO' OR upper_p_iso = 'EC'
        -- Colômbia e Equador usam 2 dígitos na base16h e 1 na base32
        THEN
        (
          CASE
          WHEN p_base = 16
          THEN ( ( (((id::bit(64)<<27)::bit(8))>>3) # codebits::bit(8) ) = 0::bit(8) ) -- 2 dígitos base16h
          ELSE ( (   (id::bit(64)<<27)::bit(5)      # codebits::bit(5) ) = 0::bit(5) ) -- 1 digito  base32
          END
        )
        WHEN upper_p_iso = 'UY'
        -- Uruguai usa 1 ou 2 dígitos na base32
        -- Uruguai usa 1, 2 ou 3 dígitos na base16h
        -- Uruguai usa recodificação
        THEN
        (
          CASE
          WHEN p_base = 16
          THEN
              (
                CASE
                WHEN codebits::bit(4) <> b'0000' AND codebits::bit(4) <> b'0001' AND codebits::bit(4) <> b'1110'
                THEN ( (id::bit(64)<<28)::bit(4) # codebits::bit(4) ) = 0::bit(4) -- 1 digito base16h
                ELSE ( (id::bit(64)<<28)::bit(9) # codebits::bit(9) ) = 0::bit(9) -- 2 dígitos base16h
                END
              )
          ELSE
              (
                CASE
                WHEN codebits::bit(5) <> b'00000' AND codebits::bit(5) <> b'00001' AND codebits::bit(5) <> b'01110'
                THEN ( (id::bit(64)<<27)::bit(5)  # codebits::bit(5)  ) = 0::bit(5)  -- 1 digito base32
                ELSE ( (id::bit(64)<<27)::bit(10) # codebits::bit(10) ) = 0::bit(10) -- 2 dígitos base32
                END
              )
          END
        )
        END
      )
  ) v
$f$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION libosmcodes.osmcode_decode_table(text,text,int,boolean)
  IS 'Decodes list of geocodes.'
;

-- geometrias no srid original
CREATE VIEW teste.celulasbase32sridoriginal AS
SELECT *
FROM libosmcodes.osmcode_decode_table('D,F,G,HN,HP,HQ,HR','BR',32,false)
;

-- geometrias em 4326
CREATE VIEW teste.celulasbase32transformada AS
SELECT *
FROM libosmcodes.osmcode_decode_table('D,F,G,HN,HP,HQ,HR','BR',32,true)
;
```