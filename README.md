# Intelligent Traffic Light

**A traffic light that gives more green time to the direction where cars are waiting.**
A camera watches the road, YOLOv8 finds the vehicles, ByteTrack follows each one from frame to
frame, and the signal sets each green from the number of vehicles standing still on that approach.

`Graduation project · Al-Balqa Applied University · 2024 · reworked 2026`

**Team:** Ahmad Hasasneh, Abdelrhman AbuAmashah, Lujain Al-Smadi, Farah Alzyadneh\
**Supervisor:** Dr. Aryaf Aladwan\
B.Sc. in Artificial Intelligence and Robotics, Faculty of Artificial Intelligence,
Al-Balqa Applied University, Al-Salt, Jordan (2023/2024). The 2026 rework is by Ahmad Hasasneh.

> **About this repository.** It shows the project's results. The source code is kept private;
> I am happy to walk through it in conversation.

**Demo video** of the original 2024 project:
<https://drive.google.com/file/d/1df7M-D6slysFKwhYlrVuCXmTsOK7U3SB/view?usp=sharing>

**Result video** of the 2026 rework (61 s, own recording), with an advert screen for each
direction that plays while it is red. The adverts are sample cards, not real advert clips:
<https://drive.google.com/file/d/1AEy8c25H7AjZyC-_mdTH8u4C5skGZ17N/view?usp=sharing>

## How it works

1. **Find and follow vehicles.** YOLOv8 detects cars, motorcycles, buses and trucks in each frame;
   ByteTrack gives each vehicle an ID that stays with it.
2. **Count what is waiting.** Each direction has a zone drawn on the road. A vehicle in the zone
   that has barely moved for 2 seconds counts as waiting. A line across each road counts the
   vehicles that drove through.
3. **Set the green time.** Every direction gets at least 15 s of green and at most 30 s, plus
   2 s for each waiting vehicle. Yellow (3 s) and an all-red gap (1 s) come between greens, and
   the directions take turns, so none waits for ever.
4. **Adverts at the red light.** Drivers stopped at a red light see an advert chosen to finish
   before their light turns green.

## Results

Two daylight videos, processed from start to end. The "true" counts were made separately, by
going through the video by hand, without the detector.

### Own recording: a two-way road, 61 seconds

Filmed from a footbridge, one direction driving towards the camera and one away from it.

![Signal, waiting vehicles and counted vehicles over time on the project's own recording](results/own_road.png)

| Direction | Counted by the system | True count |
| --- | --- | --- |
| Towards the camera | 34 | 34 |
| Away from the camera | 27 | 27 |

| Time | Green for | Vehicles waiting (towards / away) | Green time |
| --- | --- | --- | --- |
| 0 s | towards the camera | 0 / 0 | 15 s (minimum) |
| 19 s | away from the camera | 2 / 0 | 15 s |
| 38 s | towards the camera | 2 / 0 | 19 s (15 + 2 × 2) |
| 61 s | away from the camera | 0 / 0 | 15 s |

The "waiting" vehicles in this clip are cars stopped by a shop at the roadside, not a queue at a
light: the road has no signal. The short spike in the first 4 seconds comes from the hand-held
camera moving, which shifts parked cars into the zones.

### Public sample clip: a highway, 21.5 seconds

The sample video used by the original project, scaled to 1280 × 720.

![Signal and counted vehicles over time on the public highway clip](results/highway_full_cycle.png)

| Direction | Counted by the system | True count |
| --- | --- | --- |
| Left road | 7 | 7 |
| Right road | 2 | 2 |

No vehicle stops in this clip, and the system reports 0 waiting throughout, so both greens are
the 15 s minimum. While one road is green for 15 s, the other is red for 19 s (green + yellow +
all-red), and a 10 s advert is chosen for it: the longest one that finishes at least 3 s before
its light turns green.

With the count lines placed lower in the picture, two trucks were missed: a truck is so tall that
it left the frame before its whole box had crossed the line. The lines now sit one truck height
above the bottom edge. This was fixed after seeing the miss on this same clip, so this count is not
an independent test.

### A test with waiting vehicles

To check the timing rule with real standing vehicles, one frame of the highway clip was held still
for 43 s (a constructed test, not real traffic). The system reported 3 and 2 vehicles waiting
from 2 s after the hold began, and gave green times of 15 s, 19 s and 21 s: exactly what the rule
predicts for 0, 2 and 3 waiting vehicles.

## What the 2026 rework changed

The original 2024 notebook counted the vehicles that had *already passed* and timed the lights by
the computer's clock. The rework:

- counts the vehicles **waiting now** in each zone, instead of the total that has passed;
- runs on **video time**, so the same video always gives the same decisions;
- adds **yellow and all-red** phases and **minimum and maximum** green times;
- shows adverts to drivers **at the red light**, as the project report designed them (the 2024
  code timed each advert to the green phase);
- draws each box from the detector itself, so boxes fit the vehicles;
- has **149 automated tests**.

## Limits

- **Recorded video only.** Nothing here controls a real light, so the effect on traffic has not been measured.
- **Parked is not waiting.** A car stopped at a shop counts as waiting.
- **Fixed camera assumed.** A moving camera shifts the zones.
- **Far-away queues are too small** in the picture for the detector to see.
- **Two clips, daylight only.** This checks the counting; it is not an accuracy figure.

The data behind the charts is in [`results/`](results/): one row per processed frame, with the
light, and the vehicles present, waiting and counted for each direction.

---

<div align="center">

Built with Python, YOLOv8 (ultralytics), ByteTrack and OpenCV.

</div>
