# Troubleshooting

| Problem | What to do |
|---|---|
| The page does not open | The laptop and robot must be on the same network. Use the port from the telemetry line, which is not always 8080. Over USB, the `adb reverse` port must match it. |
| `no scorable target` | The target card names the closest tag and the rule that rejected it. Set the alliance to `ANY` to see every tag. |
| `BindException: Address already in use` | Every port the dashboard tries is busy. Close whatever holds 8080 to 8089. A busy 8080 alone is normal on a Control Hub, and the OpMode uses 8082. |
| `camera 'Webcam 1' not found` | The camera has a different name in the Driver Station configuration. Type it in the **camera name** box. |
| Live view says `camera stream not ready yet - retrying` | The camera is not streaming yet. Check the `cam` chip at the top of the page (`STARTING`, `CLOSED`). The page retries every five seconds. In Limelight mode the video comes from port 5802, so a video that never appears means the robot cannot reach the Limelight. Check the chip (`LIMELIGHT:OFFLINE`) and the **host** box. |
| The OpMode reports an error | A failure in the loop does not stop the OpMode. The `OpMode error` card at the top of the page shows the exception. Include its text when you open an issue. |
| A tag shows `no pose` | The SDK detected the tag but could not solve its pose, so it is listed without range or angles. |
| The Limelight shows nothing | Check that the device name matches the Driver Station configuration and that the camera is on a pipeline with tags. |
| Push tag size is refused | The message lists the keys it found and the value it read. Include it in an issue. |
| Poses jitter | Lower the exposure, try another pose solver, or raise decimation to the smallest value that still detects the tags. |
