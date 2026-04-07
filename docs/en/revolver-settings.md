# Revolver Parameter Settings

Accessible from **Service → Parameters → 03 Screwing Station**.

<img src="../_media/3-RevolverSettings.png" width="700" alt="Revolver Settings">

## Timing Parameters

| Parameter | Value | Description |
|---|---|---|
| Screwing heads safe distance (mm) | 285 | Safe distance for the screwing head |
| Screw signal time (ms) | 1000 | Screw signal wait time |
| Screw came time (ms) | 3000 | Time to confirm screw arrival |
| Revolver set-reset time (ms) | 1000 | Revolver set/reset duration |
| Jaw setting up time (ms) | 3000 | Jaw setup time |
| Screwing tool set time (ms) | 100 | Screwing tool setup time |
| Vertical clamp set time (ms) | 100 | Vertical clamp setup time |
| Horizontal clamp set time (ms) | 2000 | Horizontal clamp setup time |

## Position Parameters

| Parameter | Value | Description |
|---|---|---|
| Distance from screwing A to fixed (mm) | 115 | Distance from screw point A to fixed point |
| A level set position (mm) | -20 | A-level reference position |
| Gripper velocity before first screw (mm/s) | 200 | Gripper speed before the first screw |
| Horizontal clamp position (mm) | 2000 | Horizontal clamp position |
| Profile Table - Sensor Distance (mm) | 140 | Profile table sensor distance |

## Revolver Position Table

Revolver positions define the **horizontal (Y-axis) position** at which the screw is driven into the profile. The machine automatically selects the Revolver whose position matches the **Screw Y Position** value entered on the Work Page. Up to 8 positions can be defined.

| Revolver | Position (mm) |
|---|---|
| Revolver 1 | 10 |
| Revolver 2 | 20 |
| Revolver 3 | 30 |
| Revolver 4 | 35 |
| Revolver 5 | 39 |
| Revolver 6 | 40 |
| Revolver 7 | 41 |
| Revolver 8 | 43 |

> **Note:** After changing parameters, press **Save Params**. The **Load Fact. Def.** button resets all parameters to factory defaults.
