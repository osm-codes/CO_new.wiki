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



## main.js
```javascript
var osmUrl	= 'https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png';
var osmAttrib	= '&copy; <a href="https://osm.org/copyright">OpenStreetMap contributors</a>';
var mapboxUrl	= 'https://api.mapbox.com/styles/v1/{id}/tiles/{z}/{x}/{y}?access_token=pk.eyJ1IjoibWFwYm94IiwiYSI6ImNpejY4NXVycTA2emYycXBndHRqcmZ3N3gifQ.rJcFIG214AriISLbB6B5aw';
var mapboxAttr	= 'Tiles from <a href="https://www.mapbox.com">Mapbox</a>.';
var osmAndMapboxAttr	= osmAttrib + ' Tiles from <a href="https://www.mapbox.com">Mapbox</a>.';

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

var code = new L.LayerGroup();
var all_codes = new L.LayerGroup();

var overlays = {
    'Current': code,
    'All': all_codes
};

var mapOptions = {
    center: [3.5,-72.3],
    zoom: 6,
    current_zoom: 6
};

var map = L.map('map',{
    center: mapOptions.center,
    zoom:   mapOptions.zoom,
    zoomControl: false,
    renderer: L.svg(),
    layers: [grayscale, code]
});
map.attributionControl.setPrefix(false);
map.on('zoom', function(e){mapOptions.current_zoom = map.getZoom();});
map.on('click', onMapClick);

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
    this.search.placeholder = 'e.g.: CO-ANT-Medellin';
    this.search.id = 'textsearchjurisdiction';
    this.button.type = 'button';
    this.button.innerHTML= "Jurisdiction";
    
    L.DomEvent.disableScrollPropagation(this.button);
    L.DomEvent.disableClickPropagation(this.button);
    L.DomEvent.disableScrollPropagation(this.search);
    L.DomEvent.disableClickPropagation(this.search);
    L.DomEvent.on(this.button, 'click', search_decode2, this.container);
    L.DomEvent.on(this.search, 'keyup', function(data){if(data.keyCode === 13){search_decode2(data);}}, this.container);
        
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
    L.DomEvent.on(this.search, 'keyup', function(data){if(data.keyCode === 13){search_decode(data);}}, this.container);
    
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
    this.search.placeholder = 'lat,lng, e.g.: 3.5,-72.3';
    this.search.id = 'latlngtextbar';
    this.button.type = 'button';
    this.button.innerHTML= "Encode";
    this.select.id = 'digits_size';
    this.select.name = 'dig';
    this.select.innerHTML = '<option value="1">1</option><option value="2">2</option><option value="3">3</option><option value="4">4</option><option value="5">5</option><option value="6">6</option><option value="7">7</option><option value="8">8</option><option value="9">9</option><option value="10">10</option><option value="11">11</option>';
    this.label.for= 'dig';
    this.label.innerHTML= 'Precision: ';

    L.DomEvent.disableScrollPropagation(this.container);
    L.DomEvent.disableClickPropagation(this.container);
    L.DomEvent.on(this.button, 'click', search_encode, this.container);
    L.DomEvent.on(this.search, 'keyup', function(data){if(data.keyCode === 13){search_encode(data);}}, this.container);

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
    L.DomEvent.on(this.button, 'click', function(e){code.clearLayers(); all_codes.clearLayers();map.setView(mapOptions.center, mapOptions.zoom);}, this.container);
        
    return this.container;
};

function search_decode(data)
{
    let input = document.getElementById('textsearchbar').value

    if(input !== null && input !== '')
    {
        code.clearLayers();
        load_geojson("https://osm.codes/co/d/" + input.toUpperCase(),style,onEachFeature);
        document.getElementById('textsearchbar').value = '';
    }
}

function search_decode2(data)
{
    let input = document.getElementById('textsearchjurisdiction').value

    if(input !== null && input !== '')
    {
        code.clearLayers();
        load_geojson("https://osm.codes/co/i/" + input,style2,onEachFeature2);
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
        var uri = "https://osm.codes/co/" + (grid.checked ? 'x' : 'e') +"/" + dig + "/geo:" + input

        var popupContent = "latlng: " + input;
        console.log(popupContent);
        code.clearLayers();
        L.marker(input.split(','),{icon: userIcon}).addTo(code).bindPopup(popupContent);
        load_geojson(uri,style,onEachFeature)
        document.getElementById('latlngtextbar').value = '';
    }
}

layers.addTo(map);
escala.addTo(map);
zoom.addTo(map);
searchJurisdiction.addTo(map);
searchDecode.addTo(map);
precision.addTo(map);
clear.addTo(map);

function onEachFeature(feature,layer)
{
    var popupContent = "";
    popupContent += "Code: " + feature.properties.code + "<br>";
    popupContent += "Short code: " + feature.properties.short_code + "<br>";
    popupContent += "Area: " + feature.properties.area + "<br>";
    popupContent += "Side: " + feature.properties.side + "<br>";

    layer.bindPopup(popupContent);
    if(feature.properties.short_code)
    {
        layer.bindTooltip(feature.properties.short_code,{permanent:true,direction:'center'});
    }
    else
    {
        layer.bindTooltip(feature.properties.code,{permanent:true,direction:'center'});
    }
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
        var geojson = L.geoJSON(data.features,{
            style: style,
            onEachFeature: onEachFeature,
        }).addTo(code);

	map.fitBounds(geojson.getBounds());

        L.geoJSON(data.features,{
            style: style,
            onEachFeature: onEachFeature
        }).addTo(all_codes);
    })
    .catch(err => {})
}

function onMapClick(e) {
    let dig = document.getElementById('digits_size').value
    let grid = document.getElementById('grid')
    var uri = "https://osm.codes/co/" + (grid.checked ? 'x' : 'e') +"/" + dig + "/geo:" + e.latlng['lat'] + "," + e.latlng['lng']

    var popupContent = "latlng: " + e.latlng['lat'] + "," + e.latlng['lng'];
    code.clearLayers();
    L.marker(e.latlng,{icon: userIcon}).addTo(code).bindPopup(popupContent);

    load_geojson(uri,style,onEachFeature)
}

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
        location ~* "/co/[ex]/([1-9]|[1][0-9])/geo:" {
          rewrite "^/co/e/(\d+)/(geo:\-?\d+\.?\d*,\-?\d+\.?\d*)"
                  /rpc/osmcode_encode2?uri=$2&code_size=$1&view_child=false
                  break;
          rewrite "^/co/x/(\d+)/(geo:\-?\d+\.?\d*,\-?\d+\.?\d*)"
                  /rpc/osmcode_encode2?uri=$2&code_size=$1&view_child=true
                  break;
          proxy_pass http://127.0.0.1:3120;
        }

        location ~* "^/co/d/[0123456789BCDFGHJKLMNPQRSTUVWXYZbcdfghjklmnpqrstuvwxyz]+$" {
          rewrite "^/co/d/([0123456789BCDFGHJKLMNPQRSTUVWXYZbcdfghjklmnpqrstuvwxyz]+$)"
                  /rpc/decode_geojson?p_code=$1
                  break;
          proxy_pass http://127.0.0.1:3120;
        }

        location ~* "^/co/d/CO-[A-Z]{3}-[A-Za-z]+(-[A-Z])?~[0123456789BCDFGHJKLMNPQRSTUVWXYZ]+$" {
          rewrite "^/co/d/(CO-[A-Z]{3}-[A-Za-z]+(-[A-Z])?~[0123456789BCDFGHJKLMNPQRSTUVWXYZ]+)$"
                  /rpc/decode_geojson2?p_code=$1
                  break;
          proxy_pass http://127.0.0.1:3120;
        }

        location ~* "^/co/d/CO-[a-zA-Z]{2,}(-[A-Z])?~[0123456789BCDFGHJKLMNPQRSTUVWXYZ]+$" {
          rewrite   "^/co/d/(CO-[a-zA-Z]{2,}(-[A-Z])?~[0123456789BCDFGHJKLMNPQRSTUVWXYZ]+)$"
                  /rpc/decode_geojson_isolevel1_only?p_code=$1
                  break;
          proxy_pass http://127.0.0.1:3120;
        }

        location ~* "^/co/d/CO-[a-zA-Z]-[a-zA-Z]+(-[A-Z])?~[0123456789BCDFGHJKLMNPQRSTUVWXYZ]+$" {
          rewrite "^/co/d/(CO-[a-zA-Z]-[a-zA-Z]+(-[A-Z])?~[0123456789BCDFGHJKLMNPQRSTUVWXYZ]+)$"
                  /rpc/decode_geojson_isolevel2_abbrev?p_code=$1
                  break;
          proxy_pass http://127.0.0.1:3120;
        }

        location ~* "^/co/i/[Cc][Oo]([\-][A-Za-z]+)?([\-][A-Za-z]+)?$" {
          rewrite "^/co/i/([Cc][Oo]([\-][A-Za-z]{3})?([\-][A-Za-z]+)?)$"
                  /rpc/isolabel_geojson?p_isolabel_ext=$1
                  break;
          proxy_pass http://127.0.0.1:3120;
        }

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
