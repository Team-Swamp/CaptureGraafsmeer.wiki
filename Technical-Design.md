We are making a geo location based route walker, with interactable object where you can make photos of with your phone.

List of big features:
* [Geo location](#geo-location)
  * [Map issue](#map-issue)
  * [The fix](#the-fix)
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

Below are two images that highlight the differences between our system and the map. The system aligns with the first image, while the map aligns with the second.

<details>
  <summary>Map with curvature</summary>

  <img src="https://upload.wikimedia.org/wikipedia/commons/9/91/Winkel_triple_projection_SW.jpg" alt="wrong map" height="400"/>
</details>
<details>
  <summary>Map without curvature</summary>

  <img src="https://cdn.britannica.com/37/245037-050-79129D52/world-map-continents-oceans.jpg" alt="wrong map" height="400"/>
</details>

### The fix
We tried multiple methods to resolve this issue. First, we attempted [various calculations for converting latitude and longitude into meters](https://github.com/Team-Swamp/CaptureGraafsmeer/pull/58) without accounting for the Earth's curvature. This didn't work because flattening a sphere is impossible. Next, we considered scaling the positions by placing the coordinates as usual and then adjusting them with a scaling factor to fit the map visually. However, this approach failed because everything became incorrect when the player moved between points.

Ultimately, we fixed the issue by manually placing every object and importing some crosswalks, then redrawing the map. This ensures that the points, the route, and the player are always accurately represented on the map.

<details>
  <summary>New map in the making</summary>

  <img src="https://github.com/Team-Swamp/CaptureGraafsmeer/assets/70578065/68ce719b-afb9-49f4-8d30-7df174b0a263" alt="ProgressNewMap" width="100px"/>
  <img src="https://github.com/Team-Swamp/CaptureGraafsmeer/assets/70578065/cabc967b-0ee7-4d2a-953b-31960bcc3ba1" alt="RouteNewMap" width="100px"/>
</details>

<img src="https://github.com/Team-Swamp/CaptureGraafsmeer/assets/70578065/7e03efd3-c91f-439a-a778-2ce5ac0516ef" alt="NewMap" height="400"/>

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