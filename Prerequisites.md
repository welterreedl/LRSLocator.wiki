### Required Prerequisites

* LRS Locator requires a map service with linear referencing capabilities
    * Eligible map services have 'LRSServer' or 'LRServer' under Supported Extensions
    * Eligible map services must have at least one registered network layer

### Recommended Prerequisites

* It is recommended that all network layers, intersection layers, and event layers have NO temporal view date to be able to use view date functionality
    * Layers should show 'N/A' under temporalViewDate

### Optional Prerequisites

* For Intersection Snapping to be available, your map service needs to have at least one registered intersection layer
* To create an Attribute Set, your map service needs to have at least one registered event layer