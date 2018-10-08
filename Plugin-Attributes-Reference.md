## Application-level attribute

* **Google API Key**

    Required. If you don't set this, you will get an error popup and a "NoApiKeys" error in the console log. Refer: https://developers.google.com/maps/documentation/javascript/get-api-key#get-an-api-key

## Component-level attributes

* **SQL Query** - query to get the data, must be three columns, e.g. `select lat, lng, weight from mydata`.

* **Map Height** - map height in pixels.

* **Google Sign-in** - Set to Yes to enable Google sign-in on the map.

* **Dissipating** - specifies whether heatmaps dissipate on zoom. Yes means the radius of influence of a data point is specified by the radius option only. When dissipating is disabled, the radius option is interpreted as a radius at zoom level 0.

* **Opacity** - the opacity of the heatmap, expressed as a number between 0 and 1.

* **Radius** - the radius of influence for each data point, in pixels.

* **Map Style** (optional) - the default map is styled as per the normal Google maps. Most heatmaps, however, are difficult to see in contrast with all the default colours, so a map style with fewer colours (e.g. greyscale or something close to it) is recommended. You can generate your own map style using [this tool](http://gmaps-samples-v3.googlecode.com/svn/trunk/styledmaps/wizard/index.html) or copy one from a site like https://snazzymaps.com/ - just click the "Copy" button on the style you like, and Paste into the plugin attribute. Refer to the Attribute help for a sample.

* **Number of Rows** - the plugin uses this to determine the maximum number of records it will read from your query. You should set this to the expected maximum number of records. The larger the dataset, the longer it will take to load.

* **No Data Found Message** - if no heatmap data is returned by your query, an InfoWindow will pop up with "No Data Found" - customise this message using this region attribute.