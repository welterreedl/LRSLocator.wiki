### Route Translation

Route Translation is the core of the LRS Locator functionality. LRS Locator is able to take a route ID registered in a network along with a measure or range of measures and provide the equivalent routes and measures in relation to other networks in the linear referencing system.

### Route Translation with a point

LRS Locator is also able to take a geographic point and translate that into a route and measure. LRS Locator does this by performing a [geometryToMeasure](https://roadsandhighwayssample.esri.com/roads/api/geometrytomeasure.html) operation containing each input point on each network layer. Only routes within 25 map units (typically meters) are collected. Each input point is compared to the results returned for that point. The closest point to the input is declared the correct result for that input. The resulting routes and measures are passed on to the core route translation function to continue to overall query.