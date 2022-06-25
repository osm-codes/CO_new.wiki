```sql
select * from (
  select osm_id, isolabel_ext, name, round(st_area(geom,true)/1000000.0) as km2
  from vw01full_jurisdiction_geom where isolabel_ext like 'CO-%' order by 4
) t where km2<6872000 and isolabel_ext ilike '%bogo%';

```
