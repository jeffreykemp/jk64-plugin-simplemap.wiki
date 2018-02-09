### Plugin Events

You can add Dynamic Actions to respond to various events from the map.

* **mapClick**

  This fires when the user clicks in the free area of the map. The event provides the following attributes accessible via Javascript:

  * `this.data.map` = the Google Map object
  * `this.data.lat` = the Latitude of the point where the user clicked
  * `this.data.lng` = the Longitude of the point where the user clicked

* **mapLoaded**

  This fires after the map has been initialised. The event provides just the one attribute accessible via Javascript:

  * `this.data.map` = the Google Map object

* **geolocate**

  This fires if the geolocate option is on and the user's current location was able to be determined. The event provides the following attributes accessible via Javascript:

  * `this.data.map` = the Google Map object
  * `this.data.lat` = the approximate Latitude of the user's current location
  * `this.data.lng` = the approximate Longitude of the user's current location

* **address**

  This fires if the Address Item has been set and the user clicks on the map. Requires the Google API key to have been provided. The Google maps geocode API will be called to determine the closest address for the chosen location. If a non-empty result is returned, the formatted address will be copied into the Address Item, and then the **address** event will be triggered. The event will pass the following attribute, accessible via Javascript:

  * `this.data.result` = the Google geocode result

  The result will be an object comprising the following attributes: