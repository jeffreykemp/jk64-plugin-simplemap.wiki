## Application-level Attributes

1. **Google API Key**

   Optional. If you don't set this, you may get a "Google Maps API warning: NoApiKeys" warning in the console log. You can add this later if required. Refer: https://developers.google.com/maps/documentation/javascript/get-api-key#get-an-api-key

## Component-level Attributes

1. **Initial Map Position** (required)

   Set the latitude and longitude as a pair of numbers to be used to position the map on page load, if no pin coordinates have been provided by the page item.

2. **Initial Zoom Level** (required)

   Set the initial map zoom level on page load, to be used if the page item has no coordinates to show.

3. **Min. Map Height** (required)

   Desired height (in pixels) of the map region. Note: the width will adjust according to the available area of the containing window.

4. **Synchronize with Item**

   Position of the marker will be retrieved from and stored in this item as a Lat,Long value. Also, if the item value is changed, the marker will be moved on the map.

5. **Marker Zoom Level**

   When the user clicks on the map, zoom the map to this level. Set to blank to not zoom on click.

6. **Marker Icon**

   URL to the icon to show for the marker. Leave blank for the default red Google pin.

7. **Enable Google Sign-In**

   Set to Yes to enable Google sign-in on the map. Only works if you set the Google API Key.

8. **Geocode Item**

   Set to a text item on the page. If the text item contains the name of a location or an address, a Google Maps Geocode search will be done and, if found, the map will be moved to that location and a pin shown. NOTE: requires a Google API key to be set at the application level.

9. **Restrict to Country code**

   Leave blank to allow geocoding to find any place on earth. Set to country code (see https://developers.google.com/public-data/docs/canonical/countries_csv for valid values) to restrict geocoder to that country.