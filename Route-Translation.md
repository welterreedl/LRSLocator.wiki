### Route Translation

Route Translation is the core of the LRS Locator functionality. LRS Locator is able to take a route ID registered in a network along with a measure or range of measures and provide the equivalent routes and measures in relation to other networks in the linear referencing system.

The core route translation function takes an input of routes and measures according to the following schema:

`{networkLayerId:<Number>, locations:[{routeId:<String>, fromMeasure:<Number>, toMeasure:<null||Number>}]}`

This is an example of how that might look with a real query:

`{networkLayerId:0, locations:[{routeId:"0242003", fromMeasure:0.0000000, toMeasure:22.5000000},{routeId:"0355201", fromMeasure:2.3221000, toMeasure:8.4576488},{routeId:"1052101", fromMeasure:5.0000000, toMeasure:null}]}`

### Route Translation with a point

LRS Locator is also able to take a geographic point and translate that into a route and measure.

The input complies with the following schema:

`[{x:<Number>,y:<Number>}]`

Coordinates must be in WGS 84 (4326).

This is an example of how that might look with a real query:

`[{x:-85.09974542,y:44.33804028}, {x:-85.63646081,y:42.07420238}, {x:-84.13182202,y:41.16926404}]`

LRS Locator does this by performing a [geometryToMeasure](https://roadsandhighwayssample.esri.com/roads/api/geometrytomeasure.html) operation containing each input point on each network layer. Only routes within the search tolerance (default 25 map units, typically meters) are collected. Each input point is compared to the results returned for that point. The closest point to the input is declared the correct result for that input. The resulting routes and measures are passed on to the core route translation function to continue to overall query.