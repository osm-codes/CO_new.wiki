Ver também https://github.com/osm-codes/CO_new/wiki/Testes-com-a-grade

## Teste retorno geojson
- encode: `http://osm.codes/co/e/\d+/geo:lat,lng`, p. ex.: http://osm.codes/co/e/1/geo:5.528510525692801,-71.54296875000001
- grade:  `http://osm.codes/co/x/\d+/geo:lat,lng`, p. ex.: http://osm.codes/co/x/1/geo:5.528510525692801,-71.54296875000001
- decode: `http://osm.codes/co/d/<Colombia-OSMcode>`, p. ex.: http://osm.codes/co/d/dD2
- jurisdição: `http://osm.codes/co/i/<isolabel_ext>`, p. ex.: http://osm.codes/co/i/CO-CUN-CarmenCarupa

## Visualização com leaflet
- encode: `http://osm.codes/co/e/\d+/`, p. ex.: http://osm.codes/co/e/1/ + clique na área da Colômbia.
- grade:  `http://osm.codes/co/x/\d+/`, p. ex.: http://osm.codes/co/x/3/ + clique na área da Colômbia.
- decode: `http://osm.codes/co/a/`, p. ex.: http://osm.codes/co/a/ + digitar código na caixa de decode (p. ex.: D).
- jurisdição: `http://osm.codes/co/a/`, p. ex.: http://osm.codes/co/a/ + digitar código na caixa de jurisdição (p. ex.: CO-CUN-CarmenCarupa)

## Criação da base de dados
```sh
pushd /var/gits/_osmc/CO_new  ; git pull ; popd
pushd /var/gits/_a4a/pg_pubLib-v1  ; git pull ; popd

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

## SQL
```sql
CREATE or replace FUNCTION libgrid_co.osmcode_encode2_ptgeom(
   p_geom     geometry(POINT),
   code_size  int       default 8,
   view_child boolean   default false,
   use_hex    boolean   default false
) RETURNS jsonb AS $f$
SELECT 
    CASE
    WHEN (code_size-1) = 0
    THEN
    (
        SELECT jsonb_build_object(
            'type', 'FeatureCollection',
            'features',
                (
                    CASE 
                    WHEN view_child IS FAlSE
                    THEN ST_AsGeoJSONb(
                        str_ggeohash_draw_cell_bybox((t2.bbox),true,9377),
                        6,0,null,
                        jsonb_build_object(
                            'code', gid_code,
                            'area', ST_Area(str_ggeohash_draw_cell_bybox((t2.bbox),false,9377)),
                            'side', SQRT(ST_Area(str_ggeohash_draw_cell_bybox((t2.bbox),false,9377)))
                            )
                        )::jsonb 
                    ELSE (
                        SELECT ST_AsGeoJSONb(
                        str_ggeohash_draw_cell_bybox((t2.bbox),true,9377),
                        6,0,null,
                        jsonb_build_object(
                            'code', gid_code,
                            'area', ST_Area(str_ggeohash_draw_cell_bybox((t2.bbox),false,9377)),
                            'side', SQRT(ST_Area(str_ggeohash_draw_cell_bybox((t2.bbox),false,9377)))
                            )
                        )::jsonb || jsonb_agg(
                            ST_AsGeoJSONb(ST_Transform(geom,4326),6,0,null,
                                jsonb_build_object(
                                    'code', substr(ghs,length(gid_code)+1,length(ghs)) ,
                                    'prefix', gid_code,
                                    'area', ST_Area(geom),
                                    'side', SQRT(ST_Area(geom))
                                    )
                                )::jsonb ) AS gj FROM libgrid_co.ggeohash_GeomsFromPrefix(gid_code,false,9377)
                        )
                    END
                )
            )
        FROM (
            SELECT CASE WHEN use_hex THEN l0.gid_code_hex ELSE l0.gid_code END as gid_code,
                    l0.bbox
            FROM libgrid_co.L0_cell262km l0,
                (SELECT CASE WHEN ST_SRID(p_geom)=9377 THEN p_geom ELSE ST_Transform(p_geom,9377) END) t(geom)
            WHERE ST_Contains(l0.geom,t.geom)
        ) t2
    )
    ELSE
    (
        SELECT jsonb_build_object(
            'type', 'FeatureCollection',
            'features',
                (
                    CASE 
                    WHEN view_child IS FAlSE
                    THEN ST_AsGeoJSONb(
                        str_ggeohash_draw_cell_bybox(
                            (jsonb_array_to_floats(j->'box')),true,9377),
                            6,0,null,
                            jsonb_build_object(
                                'code', gid_code||(j->>'code'),
                                'area', ST_Area(str_ggeohash_draw_cell_bybox((jsonb_array_to_floats(j->'box')),false,9377)),
                                'side', SQRT(ST_Area(str_ggeohash_draw_cell_bybox((jsonb_array_to_floats(j->'box')),false,9377)))
                                )
                            )::jsonb 
                    ELSE (
                        SELECT ST_AsGeoJSONb(
                        str_ggeohash_draw_cell_bybox(
                            (jsonb_array_to_floats(j->'box')),true,9377),
                            6,0,null,
                            jsonb_build_object(
                                'code', gid_code||(j->>'code'),
                                'area', ST_Area(str_ggeohash_draw_cell_bybox((jsonb_array_to_floats(j->'box')),false,9377)),
                                'side', SQRT(ST_Area(str_ggeohash_draw_cell_bybox((jsonb_array_to_floats(j->'box')),false,9377)))
                                )
                            )::jsonb || jsonb_agg(
                            ST_AsGeoJSONb(ST_Transform(geom,4326),6,0,null,
                                jsonb_build_object(
                                    'code', substr(ghs,length(gid_code||(j->>'code'))+1,length(ghs)) ,
                                    'prefix', gid_code||(j->>'code'),
                                    'area', ST_Area(geom),
                                    'side', SQRT(ST_Area(geom))
                                    )
                                )::jsonb ) AS gj FROM libgrid_co.ggeohash_GeomsFromPrefix(gid_code||(j->>'code'),false,9377)
                        )
                    END
                )
            )
        FROM (
            SELECT CASE WHEN use_hex THEN l0.gid_code_hex ELSE l0.gid_code END as gid_code,
                str_ggeohash_encode2(
                    ST_X(t.geom), ST_Y(t.geom),
                    (code_size-1),
                    CASE WHEN use_hex THEN 4 ELSE 5 END,
                    CASE WHEN use_hex THEN '0123456789abcdef' ELSE '0123456789BCDFGHJKLMNPQRSTUVWXYZ' END,
                    l0.bbox  -- cover-cell specification
                    ) AS j
            FROM libgrid_co.L0_cell262km l0,
                (SELECT CASE WHEN ST_SRID(p_geom)=9377 THEN p_geom ELSE ST_Transform(p_geom,9377) END) t(geom)
            WHERE ST_Contains(l0.geom,t.geom)
        ) t2
    )
    END
$f$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION libgrid_co.osmcode_encode2_ptgeom(geometry(POINT),int,boolean,boolean)
  IS 'Encodes geometry (of standard Colombia projection) as standard Colombia-OSMcode.'
;

CREATE or replace FUNCTION libgrid_co.osmcode_encode2(
   lat        float,
   lon        float,
   code_size  int     default 8,
   view_child boolean default false
) RETURNS jsonb AS $wrap$
  SELECT libgrid_co.osmcode_encode2_ptgeom(
      ST_SetSRID(ST_MakePoint(lon,lat),4326),
      code_size,
      view_child
    )
$wrap$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION libgrid_co.osmcode_encode2(float,float,int,boolean)
  IS 'Encodes LatLon as the standard Colombia-OSMcode. Wrap for osmcode_encode2_ptgeom(geometry)'
;

CREATE FUNCTION libgrid_co.osmcode_encode2(
  uri        text,
  code_size  int     default 8,
  view_child boolean default false
) RETURNS jsonb AS $wrap$
  SELECT libgrid_co.osmcode_encode2(latLon[1],latLon[2],code_size,view_child) -- pending uncertain_to_size
  FROM (SELECT str_geouri_decode(uri)) t(latLon)
$wrap$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION libgrid_co.osmcode_encode2(text,int,boolean)
  IS 'Encodes Geo URI to a standard Colombia-OSMcode. Wrap for osmcode_encode2(lat,lon)'
;
-- SELECT libgrid_co.osmcode_encode2('geo:-76.577,3.461');

CREATE or replace FUNCTION libgrid_co.decode_geojson(
   p_code text
) RETURNS jsonb AS $f$
  SELECT  jsonb_build_object(
    'type' , 'FeatureCollection',
    'features', ARRAY[ ST_AsGeoJSONb(ST_Transform(geom,4326),6,0,null,jsonb_build_object('code', upper(p_code), 'area', ST_Area(geom),
    'side', SQRT(ST_Area(geom))    
    ))::jsonb ]  )
    FROM (SELECT str_ggeohash_draw_cell_bybox(libgrid_co.osmcode_decode_xybox(upper(p_code)),false,9377)) t(geom)
$f$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION libgrid_co.decode_geojson(text)
  IS 'Decodes Colombia-OSMcode.'
;
--SELECT libgrid_co.decode_geojson('HX7VgYKPW');

CREATE or replace FUNCTION libgrid_co.ggeohash_GeomsFromPrefix(
  prefix text DEFAULT '',
  p_translate boolean DEFAULT false, -- true para converter em LatLong (WGS84 sem projeção)
  p_srid int DEFAULT 4326          -- WGS84
) RETURNS TABLE(ghs text, geom geometry) AS $f$
  SELECT prefix||x, str_ggeohash_draw_cell_bybox(libgrid_co.osmcode_decode_xybox(prefix||x),p_translate,p_srid)
  FROM unnest('{0,1,2,3,4,5,6,7,8,9,B,C,D,F,G,H,J,K,L,M,N,P,Q,R,S,T,U,V,W,X,Y,Z}'::text[]) t(x)
$f$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION libgrid_co.ggeohash_GeomsFromPrefix
  IS 'Return grid child-cell of Colombia-OSMcode. The parameter is the ggeohash the parent-cell, that will be a prefix for all child-cells.'
;
--SELECT libgrid_co.ggeohash_GeomsFromPrefix('HX7VGYKPW',true,9377);

CREATE or replace FUNCTION libgrid_co.isolabel_geojson(
   p_isolabel_ext text
) RETURNS jsonb AS $f$
    SELECT jsonb_build_object(
        'type', 'FeatureCollection',
        'features',
            (
                ST_AsGeoJSONb(
                    geom,
                    6,0,null,
                    jsonb_build_object(
                        'osm_id', osm_id,
                        'jurisd_base_id', jurisd_base_id,
                        'jurisd_local_id', jurisd_local_id,
                        'parent_id', parent_id,
                        'admin_level', admin_level,
                        'name', name,
                        'parent_abbrev', parent_abbrev,
                        'abbrev', abbrev,
                        'wikidata_id', wikidata_id,
                        'lexlabel', lexlabel,
                        'isolabel_ext', isolabel_ext,
                        'lex_urn', lex_urn,
                        'name_en', name_en,
                        'isolevel', isolevel,
                        'area', ST_Area(geom,true),
                        'jurisd_base_id', jurisd_base_id
                        )
                    )::jsonb 
            )
        )
    FROM ingest.vw01full_jurisdiction_geom g
    WHERE lower(g.isolabel_ext) = lower(p_isolabel_ext) AND jurisd_base_id = 170
$f$ LANGUAGE SQL IMMUTABLE;
COMMENT ON FUNCTION libgrid_co.isolabel_geojson(text)
  IS 'Return geojson of jurisdiction.'
;
--SELECT libgrid_co.isolabel_geojson('CO');

```

## main.js
```javascript
var osmUrl		= 'https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png';
var osmAttrib	= '&copy; <a href="https://osm.org/copyright">OpenStreetMap contributors</a>';
var mapboxUrl	= 'https://api.mapbox.com/styles/v1/{id}/tiles/{z}/{x}/{y}?access_token=pk.eyJ1IjoibWFwYm94IiwiYSI6ImNpejY4NXVycTA2emYycXBndHRqcmZ3N3gifQ.rJcFIG214AriISLbB6B5aw';
var mapboxAttr	= 'Tiles from <a href="https://www.mapbox.com">Mapbox</a>.';
var osmAndMapboxAttr	= osmAttrib + ' Tiles from <a href="https://www.mapbox.com">Mapbox</a>.';

var code = new L.LayerGroup();
var all_codes = new L.LayerGroup();

var openstreetmap	= L.tileLayer(osmUrl,   {attribution: osmAttrib,detectRetina: true,minZoom: 0,maxZoom: 25 }),
    grayscale		= L.tileLayer(mapboxUrl,{id:'mapbox/light-v10',attribution: osmAndMapboxAttr,detectRetina: true,maxZoom: 25 }),
    streets 		= L.tileLayer(mapboxUrl,{id:'mapbox/streets-v11',attribution: osmAndMapboxAttr,detectRetina: true,maxZoom: 25 }),
    satellite		= L.tileLayer(mapboxUrl,{id:'mapbox/satellite-v9',attribution: mapboxAttr,detectRetina: true,maxZoom: 25 }),
    satellitestreet	= L.tileLayer(mapboxUrl,{id:'mapbox/satellite-streets-v11',attribution: mapboxAttr,detectRetina: true,maxZoom: 25 })
    ;

var baseLayers = {
    'Grayscale': grayscale,
    'OpenStreetMap': openstreetmap,
    'Streets': streets,
    'Satellite': satellite,
    'Satellite and street': satellitestreet
};

var overlays = {
    'Current': code,
    'All': all_codes
};

var map = L.map('map',{
    center: [3.513421,-72.399902],
    zoom:   6,
    zoomControl: false,
    renderer: L.svg(),
    layers: [grayscale, code]
});

var LeafIcon = L.Icon.extend({
    options: {
        iconSize:[24, 24],
        iconAnchor:[12, 24],
        popupAnchor:[0, -26]
    }
});

var userIcon = new LeafIcon({iconUrl: 'images/user-marker.svg'});

var zoom   = L.control.zoom({position:'topleft'});
var layers = L.control.layers(baseLayers, overlays,{position:'topright'});
var escala = L.control.scale({position:'bottomright',imperial: false});

var searchJurisdiction = L.control({position: 'topleft'});
searchJurisdiction.onAdd = function (map) {
    this.container = L.DomUtil.create('div');
    this.label     = L.DomUtil.create('label', '', this.container);
    this.search    = L.DomUtil.create('input', '', this.container);
    this.button    = L.DomUtil.create('button','leaflet-control-button',this.container);
    
    this.search.type = 'text';
    this.search.placeholder = 'e.g.: CO-CUN-CarmenCarupa';
    this.search.id = 'textsearchjurisdiction';

    this.button.type = 'button';
    this.button.innerHTML= "Jurisdiction";
    
    L.DomEvent.disableScrollPropagation(this.button);
    L.DomEvent.disableClickPropagation(this.button);
    L.DomEvent.disableScrollPropagation(this.search);
    L.DomEvent.disableClickPropagation(this.search);
    
    L.DomEvent.on(this.button, 'click', search_decode2, this.container);
    L.DomEvent.on(this.search, 'keyup', search_decode_enter2, this.container);
        
    return this.container;
};

var searchDecode = L.control({position: 'topleft'});
searchDecode.onAdd = function (map) {
    this.container = L.DomUtil.create('div');
    this.search    = L.DomUtil.create('input', '', this.container);
    this.button    = L.DomUtil.create('button','leaflet-control-button',this.container);
    
    this.search.type = 'text';
    this.search.placeholder = 'geocode, e.g.: 3D5';
    this.search.id = 'textsearchbar';

    this.button.type = 'button';
    this.button.innerHTML= "Decode";
    
    L.DomEvent.disableScrollPropagation(this.button);
    L.DomEvent.disableClickPropagation(this.button);
    L.DomEvent.disableScrollPropagation(this.search);
    L.DomEvent.disableClickPropagation(this.search);
    
    L.DomEvent.on(this.button, 'click', search_decode, this.container);
    L.DomEvent.on(this.search, 'keyup', search_decode_enter, this.container);
    
    return this.container;
};

var precision = L.control({position: 'topleft'});
precision.onAdd = function (map) {
    this.container = L.DomUtil.create('div');
    
    this.search    = L.DomUtil.create('input', '', this.container);
    this.button    = L.DomUtil.create('button','leaflet-control-button',this.container);

    this.label     = L.DomUtil.create('label', '', this.container);
    this.select    = L.DomUtil.create('select', '', this.container);
    
    this.label2    = L.DomUtil.create('label', '', this.container);
    this.checkbox  = L.DomUtil.create('input', '', this.container);

    this.label2.for= 'grid';
    this.label2.innerHTML= ' view child cells: ';
    this.checkbox.id = 'grid';
    this.checkbox.type = 'checkbox';
    this.checkbox.value = 1;
    
    this.search.type = 'text';
    this.search.placeholder = 'lat,lng, e.g.: 3.461,-76.577';
    this.search.id = 'latlngtextbar';

    this.button.type = 'button';
    this.button.innerHTML= "Encode";
    
    L.DomEvent.disableScrollPropagation(this.button);
    L.DomEvent.disableClickPropagation(this.button);
    L.DomEvent.disableScrollPropagation(this.search);
    L.DomEvent.disableClickPropagation(this.search);
    
    L.DomEvent.on(this.button, 'click', search_encode, this.container);
    L.DomEvent.on(this.search, 'keyup', search_encode_enter, this.container);

    this.select.id = 'digits_size';
    this.select.name = 'dig';
    this.select.innerHTML = '<option value="1">1</option><option value="2">2</option><option value="3">3</option><option value="4">4</option><option value="5">5</option><option value="6">6</option><option value="7">7</option><option value="8">8</option><option value="9">9</option><option value="10">10</option><option value="11">11</option>';
    this.label.for= 'dig';
    this.label.innerHTML= 'Precision: ';

    L.DomEvent.disableScrollPropagation(this.container);
    L.DomEvent.disableClickPropagation(this.container);

    return this.container;
};

var clear = L.control({position: 'topleft'});
clear.onAdd = function (map) {
    this.container = L.DomUtil.create('div');
    this.button    = L.DomUtil.create('button','leaflet-control-button',this.container);

    this.button.type = 'button';
    this.button.innerHTML= "Clear all";
    
    L.DomEvent.disableScrollPropagation(this.button);
    L.DomEvent.disableClickPropagation(this.button);
    
    L.DomEvent.on(this.button, 'click', function(e){code.clearLayers(); all_codes.clearLayers();}, this.container);
        
    return this.container;
};

layers.addTo(map);
escala.addTo(map);
zoom.addTo(map);

const string = window.location.pathname
const regex = /\/co\/a\//

function search_decode(data)
{
    let input = document.getElementById('textsearchbar').value

    if(input !== null && input !== '')
    {
        code.clearLayers();
        load_geojson("http://osm.codes/co/d/" + input.toUpperCase(),style,onEachFeature);
        document.getElementById('textsearchbar').value = '';
    }
}

function search_decode2(data)
{
    let input = document.getElementById('textsearchjurisdiction').value

    if(input !== null && input !== '')
    {
        code.clearLayers();
        load_geojson("http://osm.codes/co/i/" + input,style2,onEachFeature2);
        document.getElementById('textsearchjurisdiction').value = '';
    }
}

function search_encode(data)
{
    let input = document.getElementById('latlngtextbar').value

    if(input !== null && input !== '')
    {
        let dig = document.getElementById('digits_size').value
        let grid = document.getElementById('grid')
        var uri = "http://osm.codes/co/" + (grid.checked ? 'x' : 'e') +"/" + dig + "/geo:" + input

        var popupContent = "latlng: " + input;
        console.log(popupContent);
        code.clearLayers();
        L.marker(input.split(','),{icon: userIcon}).addTo(code).bindPopup(popupContent);
        load_geojson(uri,style,onEachFeature)
        document.getElementById('latlngtextbar').value = '';
    }
}

function search_decode_enter(data)
{
    if(data.keyCode === 13)
    {
        search_decode(data);
    }
}

function search_decode_enter2(data)
{
    if(data.keyCode === 13)
    {
        search_decode2(data);
    }
}

function search_encode_enter(data)
{
    if(data.keyCode === 13)
    {
        search_encode(data);
    }
}

if (regex.test(string)) {
    searchJurisdiction.addTo(map);
    searchDecode.addTo(map);
    precision.addTo(map);
    clear.addTo(map);
}

function onEachFeature(feature,layer)
{
    var popupContent = "";
    popupContent += "Code: " + feature.properties.code + "<br>";
    popupContent += "Area: " + feature.properties.area + "<br>";
    popupContent += "Side: " + feature.properties.side + "<br>";

    layer.bindPopup(popupContent);
    layer.bindTooltip(feature.properties.code,{permanent:true,direction:'center'});
}

function onEachFeature2(feature,layer)
{
    var popupContent = "";
    popupContent += "osm_id: " + feature.properties.osm_id + "<br>";
    popupContent += "jurisd_base_id: " + feature.properties.jurisd_base_id + "<br>";
    popupContent += "jurisd_local_id: " + feature.properties.jurisd_local_id + "<br>";
    popupContent += "parent_id: " + feature.properties.parent_id + "<br>";
    popupContent += "admin_level: " + feature.properties.admin_level + "<br>";
    popupContent += "name: " + feature.properties.name + "<br>";
    popupContent += "parent_abbrev: " + feature.properties.parent_abbrev + "<br>";
    popupContent += "abbrev: " + feature.properties.abbrev + "<br>";
    popupContent += "wikidata_id: " + feature.properties.wikidata_id + "<br>";
    popupContent += "lexlabel: " + feature.properties.lexlabel + "<br>";
    popupContent += "isolabel_ext: " + feature.properties.isolabel_ext + "<br>";
    popupContent += "lex_urn: " + feature.properties.lex_urn + "<br>";
    popupContent += "name_en: " + feature.properties.name_en + "<br>";
    popupContent += "isolevel: " + feature.properties.isolevel + "<br>";
    popupContent += "area: " + feature.properties.area + "<br>";
    popupContent += "jurisd_base_id: " + feature.properties.jurisd_base_id + "<br>";

    layer.bindPopup(popupContent);
}

function style(feature)
{
    return {color: 'black', fillColor: 'black', fillOpacity: 0.1};               
}

function style2(feature)
{
    return {color: 'black', fillColor: 'none', fillOpacity: 0.1};               
}

function load_geojson(uri,style,onEachFeature) {
    fetch( uri )
    .then(response => {return response.json()})
    .then(data =>
    {
        L.geoJSON(data.features,{
            style: style,
            onEachFeature: onEachFeature,
        }).addTo(code);

        L.geoJSON(data.features,{
            style: style,
            onEachFeature: onEachFeature
        }).addTo(all_codes);
    })
    .catch(err => {})
}

function onMapClick(e) {
    if (!regex.test(string)) {
        var path = window.location.pathname.replace(/\/+$/,'');
        var uri = path + "/geo:" + e.latlng['lat'] + "," + e.latlng['lng']
    }
    else
    {
        let dig = document.getElementById('digits_size').value
        let grid = document.getElementById('grid')
        var uri = "http://osm.codes/co/" + (grid.checked ? 'x' : 'e') +"/" + dig + "/geo:" + e.latlng['lat'] + "," + e.latlng['lng']
    }

    var popupContent = "latlng: " + e.latlng['lat'] + "," + e.latlng['lng'];
    code.clearLayers();
    L.marker(e.latlng,{icon: userIcon}).addTo(code).bindPopup(popupContent);

    load_geojson(uri,style,onEachFeature)
}

map.on('click', onMapClick);
```

## index.html
```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
<title>osmcodes CO</title>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content=""/>
<meta name="keywords" content=""/>
<meta name="author" content=""/>
<link rel="stylesheet" href="style.css"/>
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.8.0/dist/leaflet.css" integrity="sha512-hoalWLoI8r4UszCkZ5kL8vayOGVae1oxXe/2A4AO6J9+580uKHDO3JdHb7NzwwzK5xr/Fs0W40kiNHxM9vyTtQ==" crossorigin="" />
</head>
<body>
<section id="map"></section>
<script src="https://unpkg.com/leaflet@1.8.0/dist/leaflet.js" integrity="sha512-BB3hKbKWOc9Ez/TAwyWxNXeoV9c1v6FIeYiBieIWkpLjauysF18NzgR1MBNBXf8/KABdlkX68nAhlwcDFLGPCQ==" crossorigin=""></script>
<script src="main.js"></script>
</body>
</html>
```

## nginx em osm.codes
```nginx
        location ~* "/co/e/([1-9]|[1][0-9])/geo:" {
          rewrite "^/co/e/?(\d+)/?(geo:\-?\d+\.?\d*,\-?\d+\.?\d*)"
                  /rpc/osmcode_encode2?uri=$2&code_size=$1&view_child=false
                  break;
          proxy_pass http://127.0.0.1:3120;
        }

        location ~* "^/co/d/[0123456789BCDFGHJKLMNPQRSTUVWXYZbcdfghjklmnpqrstuvwxyz]+$" {
          rewrite "^/co/d/?([0123456789BCDFGHJKLMNPQRSTUVWXYZbcdfghjklmnpqrstuvwxyz]+$)"
                  /rpc/decode_geojson?p_code=$1
                  break;
          proxy_pass http://127.0.0.1:3120;
        }

        location ~* "/co/x/([1-9]|[1][0-9])/geo:" {
          rewrite "^/co/x/?(\d+)/?(geo:\-?\d+\.?\d*,\-?\d+\.?\d*)"
                  /rpc/osmcode_encode2?uri=$2&code_size=$1&view_child=true
                  break;
          proxy_pass http://127.0.0.1:3120;
        }

        location ~* "^/co/[ex]/([1-9]|[1][0-9])" {
                rewrite ^/co/[ex]/(\d+)/(.*)$ /co/$2 break;
        }
        location ~* "^/co/i/([A-Za-z][A-Za-z])[\-]?([A-Za-z0-9]+)?[\-]?([A-Za-z0-9]+)?$" {
          rewrite "^/co/i/(([A-Za-z][A-Za-z])[\-]?([A-Za-z0-9]+)?[\-]?([A-Za-z0-9]+)?)$"
                  /rpc/isolabel_geojson?p_isolabel_ext=$1
                  break;
          proxy_pass http://127.0.0.1:3120;
        }
```
