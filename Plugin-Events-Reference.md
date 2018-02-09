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

  * `this.data.result` = the [GeocoderResult](https://developers.google.com/maps/documentation/javascript/reference#GeocoderResult) - this will be an object comprising the following attributes, among others:
    * `address_components` - an array of [GeocoderAddressComponent](https://developers.google.com/maps/documentation/javascript/reference#GeocoderAddressComponent), each consisting of an array of types (usually the first one is the most useful, e.g. "street_number"), a `short_name` and a `long_name`.
    * `formatted_address` - the formatted address string (copied into Address Item)

  For example, the following javascript could be put in a dynamic action which would search for certain desired components from the address and put them in items on the page:
```
var components = this.data.result.address_components;

for (i=0; i<components.length; i++) {

  apex.debug(components[i].types[0]+"="+components[i].short_name+" ("+components[i].long_name+")");

  switch (components[i].types[0]) {
  case "street_number" :
    $s("P1_STREET_NUMBER", components[i].short_name);
    break;
  case "route" :
    $s("P1_STREET_NAME", components[i].short_name);
    break;
  case "locality" :
    $s("P1_LOCALITY", components[i].short_name);
    break;
  case "administrative_area_level_1" :
    $s("P1_STATE", components[i].short_name);
    $s("P1_STATE_NAME", components[i].long_name);
    break;
  case "country" :
    $s("P1_COUNTRY", components[i].short_name);
    $s("P1_COUNTRY_NAME", components[i].long_name);
    break;
  case "postal_code" :
    $s("P1_POSTCODE", components[i].short_name);
    break;
  }

}
```

   The various values that may be found in `types` may be found here: https://developers.google.com/maps/documentation/geocoding/start#Types