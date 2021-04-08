Attribute Sets are a way for the user to query registered event layers.

Attribute Sets are first configured in the widget settings. Attribute sets can be made to include multiple fields from multiple registered event layers. 

The following fields are added to all attribute sets and cannot be removed:
* Network
* Route ID
* From Measure
* To Measure
* View Date

Querying for attribute sets is done when enabled in the attribute set pane at the time of a search. A more specific attribute set can be selected in the same pane. The input is the same as the type used with the core route translation. A more specific attribute set can be selected in the same pane. When a query is executed, two separate queries are performed for single measures and measure ranges separately. This is done because you cannot single measures and measure ranges when performing a [queryAttributeSet](https://roadsandhighwayssample.esri.com/roads/api/queryattributeset.html) operation.

This operation returns properly segmented results based on the input attribute set definition. These results are appended to the ones returned by the base route translation functionality. The network and route ID attached to the results is the same as the input. 