
https://user-images.githubusercontent.com/8357006/231356135-600a201d-5f35-4aaa-bad0-c59e30e1bdaa.mp4

### Geo Maps Content Block Config

`{"query": "{ geoConfig { lat lng zoom } }"}`

### Geo Shapefiles

`{"query": "{ geoShapefiles { id title description shapefile } }"}`

`{"query": "{ geoShapefiles(title: "String") { id title description shapefile } }"}`

### Geo Shapedatas

`{"query": "{ geoShapedata { id data geom } }"}`

`{"query": "{ geoShapedata(name: ["String"]) { id data geom } }"}`

### Geo Scopes

`{"query": "{ geoScope { id name { translation(locale: "en") } geom } }"}`

`{"query": "{ geoScope(name: ["String"]) { id name { translation(locale: "en") } geom } }"}`


