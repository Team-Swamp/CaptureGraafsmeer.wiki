We are making a geo location based route walker, with interactable object where you can make photos of with your phone.

List of big features:
* [Geo location](#geo-location)
* [Photobook](#photobook)
* [Introduction](#introduction)
* [Save & load system](#save-and-load-system)
* [UI statemachine](#ui-statemachine)
* [Full documentation](https://github.com/Team-Swamp/Codename-BDLMTW/wiki/Full-code-documentation)

# Geo location
> Writen by Bas

We aim to provide precise real-time user location within the game. This is achieved by retrieving latitude and longitude coordinates from Google Maps and converting them into meters. We utilize the formula: $\left(\text{latitude and longitude} \times \frac{\pi}{180}\right) \times \text{Earth's radius} \ (6378137 \ \text{meters})$, the 180 is the amount of degrees of a half circle. We convert the coordinates to meters because the scale of the area would be incorrect when using the raw coordinates due to the curvature of the Earth.

This methodology ensures an accurate navigation experience for users exploring Amsterdam-Oost within the game world.

<img src="https://github.com/Team-Swamp/Codename-BDLMTW/assets/70578065/2672c869-e23d-4f6f-9dd9-72d6e56be9fd" alt="drawing" height="400"/>

## Map issue
Our geolocation system performs flawlessly on its own. However, when we integrate our map, an issue arises: the map fails to account for the Earth's curvature. Consequently, the locations are not accurately represented. Refer to the image below for a visual illustration.

<img src="https://github.com/Team-Swamp/CaptureGraafsmeer/assets/70578065/fbfaec73-5479-476a-a146-121fafcede7d" alt="wrong map" height="400"/>

More text here!

<details>
  <summary>Map with curvature</summary>

  <img src="https://upload.wikimedia.org/wikipedia/commons/9/91/Winkel_triple_projection_SW.jpg" alt="wrong map" height="400"/>
</details>
<details>
  <summary>Map without curvature</summary>

  <img src="https://cdn.britannica.com/37/245037-050-79129D52/world-map-continents-oceans.jpg" alt="wrong map" height="400"/>
</details>

# Photobook
> Writen by Bas

> Art by Taquila

To learn about Amsterdam-oost you have a photobook. I here there are missing photo's. When you have taken a photo you will see it in the book with infotmartion about so you can learn form it. You can flip throught the pages and see you collection. This will be saved between play session, even if you accedentally close the game.

<img src="https://github.com/Team-Swamp/CaptureGraafsmeer/assets/70578065/3c73d482-8839-40c6-bd9b-5d5064e53519" alt="drawing" height="400"/>
<img src="https://github.com/Team-Swamp/Codename-BDLMTW/assets/70578065/30b1aa98-d304-4c75-9692-a4d0ed8196c3" alt="drawing" height="400"/>

# Introduction
> Writen by Bas

> Art by Taquila

The client asked if we could add an introdution to the game, so we made a simple introduction. It's a panel with mulitple pages there you can go through, there is a photo and some text in each. It will also show when playing for the first time. It can be closed, only when having seen the last page.

<img src="https://github.com/Team-Swamp/CaptureGraafsmeer/assets/70578065/4446e7c8-74f2-4f2f-987f-6d96a22ae396" alt="drawing" height="400"/>
<img src="https://github.com/Team-Swamp/Codename-BDLMTW/assets/70578065/54e647ff-30f3-4053-a236-82492d735faa" alt="drawing" height="400"/>

# Save and load system
> Written by Martijn

Text

# UI Statemachine
> Written by William

Text