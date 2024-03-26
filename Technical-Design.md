We are making a geo location based route walker, with interactable object where you can make photos of with your phone.

List of big features:
* [Geo location](#geo-location)
* Photo taking
* Swiping
* Camera controller
* Photobook
* [Full documentation](#full-documentation)

# Geo location
> Writen by Bas

We aim to provide precise real-time user location within the game. This is achieved by retrieving latitude and longitude coordinates from Google Maps and converting them into meters. We utilize the formula: (`latitude` [or `longitude`] * `π` / `180`) * `Earth's radius` [6378137 meters]. We convert the coordinates to meters because the scale of the area would be incorrect when using the raw coordinates due to the curvature of the Earth.

This methodology ensures an accurate navigation experience for users exploring Amsterdam-Oost within the game world.

/ Image or gif here /

# Full documentation
Here a list of everything that is in this project.

* Feature a
* Feature b
* Feature c