# Parking Simulator

**English** · [简体中文](README.zh-CN.md)

Practice parking a [Subaru Forester](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html?vehicle=forester) or a [Toyota Corolla](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html?vehicle=corolla) in your browser. Switch between the driver's seat, a bird's-eye view and the rear camera to see how a turn changes the clearance at each corner.

**[Start parking](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html)** · [Drive in Boston](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html#drive=marked-2) · [All exercises](https://boyden.github.io/Parking-Simulator/)

## Try backing into a garage

1. Open the [garage exercise](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html#garage). Press **P** to watch the demo, then press **P** again just as the car starts to turn.
2. Press **2** to check the mirrors, **4** to see the rear wall and **3** to check the angle from above. Each view shows the same moment.
3. Press **R** to restart. In the settings below the scene, move both neighboring cars closer to the lines. Try the same turn and compare the clearances.

## More exercises

| Exercise | What to look for |
| --- | --- |
| [Parallel parking](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html) | Watch the front corner swing past the parked car as you reverse. |
| [Right-angle turn](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html#turn=right,4,0.5) | See how much closer the inside rear wheel passes to the corner than the front wheel. |
| [Cabin view](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html#cabin) | Look around the pillars and compare what each mirror shows. |
| [Sight lines](https://boyden.github.io/Parking-Simulator/Sight-Test.html) | Change your eye height and see how much of the road the hood hides. |
| [Boston parking map](https://boyden.github.io/Parking-Simulator/Mission-Hill-HMS.html) | Pick a practice location around Mission Hill and the Longwood Medical Area. |

## Controls

Both cars use the same controls in parking practice, the [road test](https://boyden.github.io/Parking-Simulator/Parking-Simulator.html#roadtest) and Boston driving.

| Action | Controls |
| --- | --- |
| Drive or reverse | Hold **W** or **↑** to drive forward, or **↓** to reverse. Release to coast. Hold the opposite direction to slow to a stop and then change direction. |
| Brake | Press **Space** or **B**. |
| Steer | Hold **A / D** or **← / →**. The wheel returns to center when you release the key. Press **C** to center it immediately. |
| Shift and reverse | Press **Shift** to move up one gear. Hold **S** to downshift through the gears. In D1, S brakes while moving forward; keep holding to reverse automatically once stopped, or release to remain stopped in D1. |
| Switch views | **1** exterior, **2** driver, **3** overhead, **4** rear camera |
| Restart | **R** restarts the current exercise or road test section. In Boston driving it returns you to the starting point. |

On a phone, use the on-screen buttons to steer and drive. Hold the downshift button to shift down; in D1, keep holding to reverse once stopped, or release to stay stopped. Drag the scene to look around.

In parking practice and the road test, the full-lock buttons and steering slider hold the angle you set. The lane change exercise also offers a quarter turn in either direction. Use the nudge buttons for small adjustments after stopping.

In parking practice, press **Z** to undo or **P** to play or pause a demo. Press **M** for the road test route or the Boston map. **Esc** leaves Boston driving.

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

The simulation uses the US-market 2021 Forester Premium and 2021 Corolla LE sedan as references. We adapted the Corolla body from [Nieve5677’s 2020 sedan model](https://sketchfab.com/3d-models/toyota-corolla-sedan-regular-2020-e595afd4ec5745a08f95cc5baeaa5ef0) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) and built the dashboard, steering wheel, center console and door panels in Blender using 2021 US LE references. Vehicle clearances, sight lines and street geometry are estimates. Check your surroundings and posted signs before parking in real life.

The [home page](https://boyden.github.io/Parking-Simulator/) credits the cover image, adapted from [tonielpro520's 2020 Subaru Forester](https://sketchfab.com/3d-models/2020-subaru-forester-611ae23685c14134b5a4f3decde248e9) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Open the vehicle and color menu in parking practice for the full model list, authors and modifications. The [parking map](https://boyden.github.io/Parking-Simulator/Mission-Hill-HMS.html) lists the Boston data sources.
