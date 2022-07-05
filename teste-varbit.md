```sql

-- https://mmcloughlin.com/posts/geohash-assembly
CREATE or replace FUNCTION spread(
  p_val varbit
) RETURNS varbit as $f$
DECLARE
 x varbit;
BEGIN
  x := p_val;
  x := (x | (x << 16)) & x'0000ffff0000ffff';
  x := (x | (x <<  8)) & x'00ff00ff00ff00ff';
  x := (x | (x <<  4)) & x'0f0f0f0f0f0f0f0f';
  x := (x | (x <<  2)) & x'3333333333333333';
  x := (x | (x <<  1)) & x'5555555555555555';
  RETURN x;
END
$f$ LANGUAGE PLpgSQL IMMUTABLE;
COMMENT ON FUNCTION spread(varbit)
  IS ' .'
;
-- SELECT spread((floor((power(2,32)-1)*((1759788.0-1559788)/(1821932-1559788)))::bigint)::bit(64));
-- SELECT spread((floor((power(2,32)-1)*((1759788.0-1559788)/(1821932-1559788)))::bigint)::bit(64));

--CREATE or replace FUNCTION interleave(
  --x varbit,  -- Center X
  --y varbit   -- Center Y
--) RETURNS varbit AS $f$
--SELECT spread(x) | ( spread(y) << 1 )
--$f$ LANGUAGE SQL IMMUTABLE;
--COMMENT ON FUNCTION interleave(varbit,varbit)
  --IS ' .'
--;
-- SELECT interleave((floor((power(2,32)-1)*((4642144.0-4442144)/(4704288-4442144)))::bigint)::bit(64),(floor((power(2,32)-1)*((1759788.0-1559788)/(1821932-1559788)))::bigint)::bit(64));

CREATE or replace FUNCTION str_ggeohash_encode222(
   x float,
   y float,
   min_x float default -90.,
   min_y float default -180.,
   max_x float default 90.,
   max_y float default 180.
) RETURNS varbit AS $f$
--4294967295 = power(2,32)-1
SELECT spread((floor(4294967295*((x-min_x)/(max_x-min_x)))::bigint)::bit(64)) |
       ( spread((floor(4294967295*((y-min_y)/(max_y-min_y)))::bigint)::bit(64)) << 1 ) 
       
$f$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION str_ggeohash_encode222(varbit)
  IS ' .'
;

CREATE or replace FUNCTION str_ggeohash_encode22(
   x float,
   y float,
   min_x float default -90.,
   min_y float default -180.,
   max_x float default 90.,
   max_y float default 180.
) RETURNS varbit as $f$
DECLARE
 hash_value bigint  := 0;
 safe_loop  int     := 0;
 mid        float;
BEGIN
 WHILE safe_loop < 64  LOOP
   IF safe_loop % 2 = 0 THEN
     mid := (max_y + min_y) / 2.0;
     IF y > mid THEN
       hash_value := (hash_value << 1) + 1;
       min_y := mid;
     ELSE
       hash_value := (hash_value << 1) + 0;
       max_y := mid;
     END IF;
   ELSE
     mid := (max_x + min_x) / 2.0;
     IF x > mid THEN
       hash_value := (hash_value << 1) + 1;
       min_x := mid;
     ELSE
       hash_value := (hash_value << 1) + 0;
       max_x := mid;
     END IF;
   END IF;
   safe_loop := safe_loop + 1; -- new
 END LOOP;
 RETURN  hash_value::bit(64);
END
$f$ LANGUAGE PLpgSQL IMMUTABLE;

SELECT str_ggeohash_encode22(4642144.0,1759788.0,4442144,1559788,4704288,1821932);
SELECT str_ggeohash_encode222(4642144.0,1759788.0,4442144,1559788,4704288,1821932);

SELECT str_ggeohash_encode22(4653144.0,1799788.0,4442144,1559788,4704288,1821932);
SELECT str_ggeohash_encode222(4653144.0,1799788.0,4442144,1559788,4704288,1821932);

EXPLAIN ANALYZE SELECT str_ggeohash_encode22(4653144.0,1799788.0,4442144,1559788,4704288,1821932);
EXPLAIN ANALYZE SELECT str_ggeohash_encode222(4653144.0,1799788.0,4442144,1559788,4704288,1821932);

```