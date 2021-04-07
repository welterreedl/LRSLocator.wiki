Intersection Snapping is capability built into LRS Locator that allows users to snap onto an intersection point when performing a map click action.

This is done by querying the features in the selected intersection layer by the current map extent. Each search is performed with a temporal view date that uses the current set view date.

These points refresh on the map each time:
* The view date changes
* The map extent changes
* A map click based tool is toggled on in LRS Locator
* Intersection snapping is toggled on

The current status is provided on the bottom of the intersection snapping pane and shows one of the following:
* Not Active: Shown if intersection snapping is not enabled or if a map click based tool is not active
* Not Active (Zoom in): Shown if intersection snapping is possible, but the current map extent is too large. (This is done to prevent unnecessarily large searches)
* Loading...: Shown when waiting for a query to resolve
* Ready (number of points): Shown when intersection snapping is ready along with how many points are currently on the map

A visual indicator will appear on the map whenever the map cursor is within 17 pixels of a snapping point. This visual indicator can be preconfigured.

When a map click is performed while a visual indicator is present, the resulting point is of the same location as the visual indicator or snapping point.