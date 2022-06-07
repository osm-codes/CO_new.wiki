Interface simples com leflet: http://osm.codes/co/

Ver também https://github.com/osm-codes/CO_new/wiki/Testes-com-a-grade

Teste retorno geojson:

```sql
CREATE or replace FUNCTION libgrid_co.osmcode_encode2_ptgeom(
   p_geom    geometry(POINT),
   code_size int       default 8,
   use_hex   boolean   default false
) RETURNS jsonb AS $f$

  SELECT  jsonb_build_object( 'code',gid_code||(j->>'code'),  'box',j->'box' , 'type' , 'FeatureCollection', 'features', ARRAY[    Jsonb_build_object('type', 'Feature', 'geometry',ST_AsGeoJSON(str_ggeohash_draw_cell_bybox(jsonb_array_to_floats(j->'box'),true,9377))::jsonb) ]  )
  FROM (
    SELECT CASE WHEN use_hex THEN l0.gid_code_hex ELSE l0.gid_code END as gid_code,
           str_ggeohash_encode2(
              ST_X(t.geom), ST_Y(t.geom),
              code_size,
              CASE WHEN use_hex THEN 4 ELSE 5 END,
              CASE WHEN use_hex THEN '0123456789abcdef' ELSE '0123456789BCDFGHJKLMNPQRSTUVWXYZ' END,
              l0.bbox  -- cover-cell specification
            ) AS j
    FROM libgrid_co.L0_cell262km l0,
         (SELECT CASE WHEN ST_SRID(p_geom)=9377 THEN p_geom ELSE ST_Transform(p_geom,9377) END) t(geom)
    WHERE ST_Contains(l0.geom,t.geom)
  ) t2
$f$ LANGUAGE SQL IMMUTABLE;
```

Trecho nginx dentro de osm.codes:

```nginx
location /co/geo: {
  rewrite "^/co/?(geo:\-?\d+\.?\d*,\-?\d+\.?\d*)"
          /rpc/osmcode_encode2?uri=$1
          break;
  proxy_pass http://127.0.0.1:3120;
}
```

java script:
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

var zoom      = L.control.zoom({position:'topleft'});
var layers    = L.control.layers(baseLayers, overlays,{position:'topright'});
var escala    = L.control.scale({position:'bottomright',imperial: false});

layers.addTo(map);
escala.addTo(map);
zoom.addTo(map);

var path = window.location.pathname.replace(/\/+$/,'');

function onMapClick(e) {
    fetch( path + "/geo:" + e.latlng['lat'] + "," + e.latlng['lng'] )
    .then(response => {return response.json()})
    .then(data =>
    {
        //console.log(data);
        code.clearLayers();
        
        var popupContent = "latlng: " + e.latlng['lat'] + "," + e.latlng['lng'];
        //popupContent += "<br>bbox: " + JSON.stringify(data.box);
        
        //L.marker(e.latlng,{icon: userIcon}).addTo(code).bindPopup(popupContent).openPopup();
	L.marker(e.latlng,{icon: userIcon}).addTo(code).bindPopup(popupContent);

        L.geoJSON(data.features,{
            style:
                function(feature)
                {
                    return {color: 'black', fillColor: 'black', fillOpacity: 0.1, dashArray: '1',};
                },
            onEachFeature:
                function onEachFeature(feature,layer)
                {
                    var popupContent1 = "";

                    popupContent1 += "Code: " + feature.properties.code + "<br>";
		    popupContent1 += "Area: " + feature.properties.area + "<br>";
		    popupContent1 += "Side: " + feature.properties.side + "<br>";

                    layer.bindPopup(popupContent1);
		    layer.bindTooltip(feature.properties.code,{permanent:true,direction:'center'});
                },
//             pointToLayer:
//                 function(feature,latlng)
//                 {
//                 },
//             filter:
//                 function(feature,layer)
//                 {
//                 }
	}).addTo(code);

        L.geoJSON(data.features,{
            style:
                function(feature)
                {
                    
			return {color: 'black', fillColor: 'black', fillOpacity: 0.1, dashArray: '1',};               
		},
            onEachFeature:
                function onEachFeature(feature,layer)
                {
                    var popupContent1 = "";

                    popupContent1 += "Code: " + feature.properties.code + "<br>";
		    popupContent1 += "Area: " + feature.properties.area + "<br>";
		    popupContent1 += "Side: " + feature.properties.side + "<br>";

                    layer.bindPopup(popupContent1);
		    layer.bindTooltip(feature.properties.code,{permanent:true,direction:'center'});
                }
	}).addTo(all_codes);
    })
    .catch(err =>
    {
    })
}

map.on('click', onMapClick);
```