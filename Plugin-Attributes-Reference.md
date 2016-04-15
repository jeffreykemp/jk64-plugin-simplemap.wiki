## Application-level Attributes

* **Google API Key**

   Optional. If you don't set this, you may get a "Google Maps API warning: NoApiKeys" warning in the console log. You can add this later if required. Refer: https://developers.google.com/maps/documentation/javascript/get-api-key#get-an-api-key

## Component-level Attributes

* **Initial Map Position** (required)

   Set the latitude and longitude as a pair of numbers to be used to position the map on page load, if no pin coordinates have been provided by the page item.

* **Initial Zoom Level** (required)

   Set the initial map zoom level on page load, to be used if the page item has no coordinates to show.

* **Min. Map Height** (required)

   Desired height (in pixels) of the map region. Note: the width will adjust according to the available area of the containing window.

* **Synchronize with Item**

   Position of the marker will be retrieved from and stored in this item as a Lat,Long value. Also, if the item value is changed, the marker will be moved on the map.

* **Marker Zoom Level**

   When the user clicks on the map, zoom the map to this level. Set to blank to not zoom on click.

* **Marker Icon**

   URL to the icon to show for the marker. Leave blank for the default red Google pin.

* **Enable Google Sign-In**

   Set to Yes to enable Google sign-in on the map. Only works if you set the Google API Key.

* **Geocode Item**

   Set to a text item on the page. If the text item contains the name of a location or an address, a Google Maps Geocode search will be done and, if found, the map will be moved to that location and a pin shown. NOTE: requires a Google API key to be set at the application level.

* **Restrict to Country code**

   Leave blank to allow geocoding to find any place on earth. Set to country code (see https://developers.google.com/public-data/docs/canonical/countries_csv for valid values) to restrict geocoder to that country.

* **Map Style**

   The default map is styled as per the normal Google maps. You can generate map styles using [this tool](http://gmaps-samples-v3.googlecode.com/svn/trunk/styledmaps/wizard/index.html). Another way is to copy one from a site like https://snazzymaps.com/ - just click the "Copy" button on the style you like, and Paste into the plugin attribute. Refer to the Attribute help for a sample.

* **Address Item** 

   Google API Key required. When the user clicks a point on the map, a Google Maps reverse geocode will be executed and the first result (usually the address) will be copied to the item you specify here.

* **Geolocate**

   If set to Yes, on load the map will attempt to determine the user's location (it will probably ask the user for permission first) and pan to that location. If successful, the **geolocate** event will be triggered. For example, you could then put a marker at that location with some Dynamic Action javascript, e.g.: `click_mymap(this.data.lat,this.data.lng)` (assuming your region static id is `mymap`).

* **Zoom on Geolocate**

   If Geolocate is Yes, if the map is able to determine the user's location it will zoom to this level.

* **Read-only**

   By default, this plugin allows the user to click the map to move the marker. To make the map "readonly" (i.e. disallow the user from moving the marker), set this to a PL/SQL expression that evaluates to TRUE.