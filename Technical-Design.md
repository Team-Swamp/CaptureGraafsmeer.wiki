We are making a geo location based route walker, with interactable object where you can make photos of with your phone.

List of big features:
* [Geo location](#geo-location)
* [Photobook](#photobook)
* Swiping
* Camera controller
* [Full documentation](https://github.com/Team-Swamp/Codename-BDLMTW/wiki/Full-code-documentation)

# Geo location
> Writen by Bas

We aim to provide precise real-time user location within the game. This is achieved by retrieving latitude and longitude coordinates from Google Maps and converting them into meters. We utilize the formula: (`latitude and longitude` * `π` / `180`) * `Earth's radius` (6378137 meters), the 180 is the amount of degrees of a half circle. We convert the coordinates to meters because the scale of the area would be incorrect when using the raw coordinates due to the curvature of the Earth.

This methodology ensures an accurate navigation experience for users exploring Amsterdam-Oost within the game world.

<img src="https://github.com/Team-Swamp/Codename-BDLMTW/assets/70578065/2672c869-e23d-4f6f-9dd9-72d6e56be9fd" alt="drawing" width="200"/>

# Photobook
> Writen by Bas

To learn about Amsterdam-oost you have a photobook. I here there are missing photo's. When you have taken a photo you will see it in the book with infotmartion about so you can learn form it. You can flip throught the pages and see you collection. This will be saved between play session, even if you accedentally close the game.

<img src="https://github.com/Team-Swamp/Codename-BDLMTW/assets/70578065/30b1aa98-d304-4c75-9692-a4d0ed8196c3" alt="drawing" width="200"/>