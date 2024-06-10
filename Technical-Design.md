We are making a geo location based route walker, with interactable object where you can make photos of with your phone.

List of big features:
* [Geo location](#geo-location)
  * [Map issue](#map-issue)
  * [The fix](#the-fix)
* [Save & load system](#save-and-load-system)
  * [The problem](#the-problem)
  * [Development issue](#development-issue)
  * [The solution](#the-solution)
* [UI statemachine](#ui-statemachine)
  * [What was the problem?](#what-was-the-problem)
  * [How does it work?](#how-does-it-work)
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

  <img src="https://upload.wikimedia.org/wikipedia/commons/9/91/Winkel_triple_projection_SW.jpg" alt="wrong map" height="300"/>
</details>
<details>
  <summary>Map without curvature</summary>

  <img src="https://cdn.britannica.com/37/245037-050-79129D52/world-map-continents-oceans.jpg" alt="wrong map" height="300"/>
</details>

## The fix
We tried multiple methods to resolve this issue. First, we attempted [various calculations for converting latitude and longitude into meters](https://github.com/Team-Swamp/CaptureGraafsmeer/pull/58) without accounting for the Earth's curvature. This didn't work because flattening a sphere is impossible. Next, we considered scaling the positions by placing the coordinates as usual and then adjusting them with a scaling factor to fit the map visually. However, this approach failed because everything became incorrect when the player moved between points.

Ultimately, we fixed the issue by manually placing every object and importing some crosswalks, then redrawing the map. This ensures that the points, the route, and the player are always accurately represented on the map.

<details>
  <summary>New map in the making</summary>

  <img src="https://github.com/Team-Swamp/CaptureGraafsmeer/assets/70578065/68ce719b-afb9-49f4-8d30-7df174b0a263" alt="ProgressNewMap" height="300"/>
  <img src="https://github.com/Team-Swamp/CaptureGraafsmeer/assets/70578065/cabc967b-0ee7-4d2a-953b-31960bcc3ba1" alt="RouteNewMap" height="300"/>
</details>

<img src="https://github.com/Team-Swamp/CaptureGraafsmeer/assets/70578065/7e03efd3-c91f-439a-a778-2ce5ac0516ef" alt="NewMap" height="400"/>


# Save and load system
> Written by Martijn

The game makes use of a visual route to guide the user along the path that the app takes them on. The line stretches out from the user's current location to the next 'waypoint'. The waypoints are in a list that decides in which order they are. When the user reaches said waypoint, the waypoint gets removed and the line adapts to guide the user to the next waypoint. This repeats itself until the user is at the end of the route.

## The problem
If for any reason the app would crash, restart, or stop working in any way, and the user would have to launch the app again, the route would be reset. To counteract this from happening, the only thing to do was implement a save and load system.

## Development issue
During the designing of the save and load system, there were multiple ways to store and read the data that needed to be saved in order to make sure the user's walking progress would not be reset accidentally. The initial idea was to take the list of waypoints and save that list to JSON, then update that list when the player would reach the next waypoint. This however proved to be too difficult and time consuming to properly implement into the app.

## The solution
The solution to this problem would be to implement a number. This number goes up every time the user reaches a waypoint. When the user reaches a waypoint it will also save that number as data in the PlayerPrefs. If the user would have to restart their app, the app would look at the number of waypoints reached, and consequently remove that many waypoints from the appropriate list. This also made it so the data wouldn't have to be translated every time it would be saved or loaded.

<img src="https://github.com/Team-Swamp/CaptureGraafsmeer/assets/70641223/85adb08a-32e3-4432-9540-dca00a04291e" alt="PlayerprefsSaving" height="500"/>


# UI Statemachine

> Written by William

Our game heavily depends on the correct usage of User Interfaces. The user should be able to efficiently move from one state of the UI to the other. To prevent any issues with multiple states being opened we've decided to create a Statemachine for the UI.

## What was the problem?

During testing we've found out that due to some weird trick, the user was able to open almost all of the UI elements at once. They would open the Photobook and the introduction causing various bugs. This is why we as a team decided to create the statemachine.

## How does it work?

The Statemachine has four different scripts that work in tandem with each-other. The first script is a simple Enum that's responsible for the various states of the statemachine. The second script is another very simple script which wraps the Enum in a class. This script allows for us to assign the state to various objects. The third script is also very simple and allows the usage of Unity events to change the state. The third script is the actual UI Manager. This script is responsible for telling which state can flow into which, what happens in the various states and keeping track of which state you're currently in by displaying it in the editor.

<img src="https://github.com/Team-Swamp/CaptureGraafsmeer/assets/70636740/ee8d320e-2803-435a-86a5-1e3729a9f3fd" alt="drawing" height="400"/>