A search can be created one of three ways. You can initiate a search by route, by point, or by CSV.

When searching by route, you choose the network layer you want to search, the route, and the measure or range of measures you want to locate. Once 'Locate' is clicked, the location is fed into the core route translation functions to complete the search.

You can toggle the draw tools on the end of each textbox to select either a route or measure on the map.

When searching by point, you can either manually enter coordinates in WGS 84 or you can toggle the draw tool to the right of the pane to drop a point on the map. An indicator is placed on the map marking that location. Once 'Locate' is clicked, this point is translated to a route and measure, then fed into the core route translation functions to complete a search.

When searching by CSV, you can either choose a file from your file directory or drag and drop the file on the search pane. If the file is valid, a popup will appear that will allow you to configure your search. You may search by 'Route and measure' or 'Geometry (point)'. 'Route and measure' carries the same theme as searching 'by Route', while 'Geometry (point)' carries the same theme as searching 'by Point'. Choose 'Route and measure' if your CSV has separate fields that contain a route ID and a singular measure or a range of measures. Choose 'Geometry (point)' if your CSV has separate fields that contain a latitude and longitude in WGS 84. You will then have to map which fields describe this information. If you choose 'Route and measure', make sure to also select the correct network layer the data is registered to. Once fields are mapped, click 'Locate' to initiate the search. Results make take around 90 seconds to collect depending on the performance of the map service and how many locations are being queried.

CSV files are processed with [Papa Parse](https://www.papaparse.com/) and must be less than 2 MB. Only the first 50 rows are processed (not including column headers). This is done for performance reasons.

By default, previous results are cleared when a new search is completed. To prevent this, enable 'Add new searches to current results' and new results will be appended to old results in the 'Results' tab.

By clicking the gear icon next to the 'Locate' button, you are also able to control the search tolerance of map click searches and the measure precision in decimal places of future results.