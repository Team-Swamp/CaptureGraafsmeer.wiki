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
WIP
> Writen by Bas

In our game, the Photo Book feature aims to encapsulate the essence of players' adventures, providing a tangible journey through their in-game experiences. The Photo Book serves as a digital album, offering players a captivating visual narrative of their gameplay adventures, preserving memorable moments for posterity.