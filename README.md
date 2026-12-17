# Forester SK Parking Simulator

**English** · [简体中文](README.zh-CN.md)

Practice parking a Subaru Forester in your browser. Switch between the driver's seat, a bird's-eye view and the rear camera to see how a turn changes the clearance at each corner.

**[Start parking](https://boyden.github.io/Parking-Simulator/Forester-SK-3D.html)** · [Drive in Boston](https://boyden.github.io/Parking-Simulator/Forester-SK-3D.html#drive=marked-2) · [All exercises](https://boyden.github.io/Parking-Simulator/)

## Try backing into a garage

1. Open the [garage exercise](https://boyden.github.io/Parking-Simulator/Forester-SK-3D.html#garage). Press **P** to watch the demo, then press **P** again just as the car starts to turn.
2. Press **2** to check the mirrors, **4** to see the rear wall and **3** to check the angle from above. Each view shows the same moment.
3. Press **R** to restart. In the settings below the scene, move both neighboring cars closer to the lines. Try the same turn and compare the clearances.

## More exercises

| Exercise | What to look for |
| --- | --- |
| [Parallel parking](https://boyden.github.io/Parking-Simulator/Forester-SK-3D.html) | Watch the front corner swing past the parked car as you reverse. |
| [Right-angle turn](https://boyden.github.io/Parking-Simulator/Forester-SK-3D.html#turn=right,4,0.5) | See how much closer the inside rear wheel passes to the corner than the front wheel. |
| [Cabin view](https://boyden.github.io/Parking-Simulator/Forester-SK-3D.html#cabin) | Look around the pillars and compare what each mirror shows. |
| [Sight lines](https://boyden.github.io/Parking-Simulator/Forester-SK-Sight.html) | Change your eye height and see how much of the road the hood hides. |
| [Boston parking map](https://boyden.github.io/Parking-Simulator/Mission-Hill-HMS.html) | Pick a practice location around Mission Hill and the Longwood Medical Area. |

## Controls

| Action | Parking practice | Boston driving |
| --- | --- | --- |
| Forward / reverse | Hold ↑ / ↓ and release to stop | ↑ / ↓ or W / S |
| Steer | ← / → or A / D | ← / → or A / D |
| Space | Center the steering wheel | Brake |
| 1 / 2 / 3 / 4 | Orbit / driver / overhead / rear | Chase / driver / overhead / rear |
| R | Restart the exercise | Return to the starting point |
| Other keys | **B** stop, **Z** undo, **P** play or pause the demo | **Shift** change range, **M** open the map, **Esc** return to practice |

On a phone, use the buttons below the scene to steer and drive. Drag the scene to look around. In parking practice, the steering angle stays where you leave it until you steer again or center the wheel.

## Language and units

The first visit uses **English** and **US customary units**. Open the globe button in the header to switch between English and 简体中文 or between US and Metric. The two settings are independent. This browser remembers both across the simulator, sight lines and map.

[English · US](https://boyden.github.io/Parking-Simulator/?lang=en&units=us) · [English · Metric](https://boyden.github.io/Parking-Simulator/?lang=en&units=metric) · [中文 · 美制](https://boyden.github.io/Parking-Simulator/?lang=zh&units=us) · [中文 · 公制](https://boyden.github.io/Parking-Simulator/?lang=zh&units=metric)

Use feet and inches for close maneuvers and miles for longer routes. Changing units leaves the car and the simulation in place. Technical reference tables and measurement exports keep their original units.

| Example | US customary | Metric |
| --- | --- | --- |
| Route distance | 1 mi | 1.61 km |
| Speed | 10 mph | 16.1 km/h |
| Garage space | 8.99 × 18.01 ft | 2.74 m × 5.49 m |
| Small adjustment | 3.94 in | 10 cm |

These conversions are rounded. The garage dimensions describe the simulated parking space.

## Run locally

Use a recent browser with WebGL and gzip decompression. Models load on demand, so the first visit may take a moment. Sight-line test records stay in the current browser and can be backed up from the sight-line page.

After cloning or downloading this repository, run the following command from its root with Python 3.

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory docs
```

Open [localhost on port 8000](http://127.0.0.1:8000/). Press **Ctrl+C** in the terminal to stop the server.

## Scope and credits

The simulation uses the US-market 2021 Forester Premium as its reference. Vehicle clearances, sight lines and street geometry are estimates. Check your surroundings and posted signs before parking in real life.

The [home page](https://boyden.github.io/Parking-Simulator/) credits the cover image, adapted from [tonielpro520's 2020 Subaru Forester](https://sketchfab.com/3d-models/2020-subaru-forester-611ae23685c14134b5a4f3decde248e9) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Open the vehicle and color menu in parking practice for the full model list, authors and modifications. The [parking map](https://boyden.github.io/Parking-Simulator/Mission-Hill-HMS.html) lists the Boston data sources.
