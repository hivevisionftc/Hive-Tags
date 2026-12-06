# Dashboard

| Group | What it controls |
|---|---|
| source | Switches between the USB webcam and the Limelight while the OpMode runs |
| camera | Live view, webcam resolution (640x480 to 1280x800), stream format (AUTO retries MJPEG/YUY2 until the camera streams - required for Arducam global-shutter cameras), exposure, gain, autofocus (continuous/auto/manual; fixed-focus lenses say so in the status line), camera name, Driver Station live view, flip upside down for a camera mounted rotated 180 degrees |
| detector | Webcam decimation and pose solver. Hidden in Limelight mode, where the camera runs its own pipeline |
| targeting | Alliance, roll limit, minimum cluster percent, minimum decision margin |
| Limelight | Device name, host, poll rate, pipeline to hold the camera on (or leave it as set on the camera), active pipeline, link to the camera's page on port 5801, push tag size |
| hive | Baseline pitch and tip threshold for the hive cell check |

The page polls ten times a second. The bar at the top shows the number of tags in view, frame rate, loop time and camera state.

## Targeting rules

A cluster is scorable when both conditions hold:

1. **Alliance.** The cluster name starts with `R` or `B` and matches the alliance you selected. It defaults to `ANY` (accept both) for tuning; set `RED` or `BLUE` for a match.
2. **Roll.** The cluster's roll is within the roll limit (default 90 degrees). Outside it, the cell is upside down and not scorable.

Two more filters are off by default: a minimum share of a cluster's tags that must be visible, and a minimum decision margin for a single tag. When nothing is scorable, the target card names the closest tag and the rule that rejected it.

The detections table always lists every tag in view — scorable or not — with its AprilTag id (all four member ids for a hive cell) and a `scorable` badge on the rows that pass the rules. Nothing is hidden by the targeting settings.

If the camera is mounted upside down, every tag reads about 180 degrees of roll and nothing is scorable. Turn on **flip upside down**: webcam frames are rotated back before detection (the live view flips too), and Limelight readings get the equivalent correction.

## Hive cell tip check

The tag cluster is on the underside of the cell, so the cluster's pitch changes when the cell tips. With a cell upright and at rest, press **calibrate baseline now** — that pitch becomes the baseline. Any cell whose pitch then differs from the baseline by more than the **tipped threshold** (default 25 degrees) is reported as tipped.

## Use it in your code

To make the same calls from your own OpMode — targeting, the tip check — see **[Use it in your code](https://hivevision.dev/hivetags/use-in-code/)**.

## Ports

| Port | Used for |
|---|---|
| 8080, then 8082 to 8089 | The dashboard. It takes the first free port. Port 8081 is skipped |
| 5801 | The Limelight's own web page, linked from the dashboard |
| 5802 | The Limelight's MJPEG feed, relayed to the live view |
| 5807 | The Limelight's REST API, used by push tag size |
