# Development

## Layout

| Path | Contents |
|---|---|
| `FtcRobotController/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/` | The detection code and dashboard |
| `FtcRobotController/TeamCode/src/test/java/org/firstinspires/ftc/teamcode/` | Unit tests |
| `FtcRobotController/simloop-starter/` | Test harness, see below |
| `docs/` | These pages and their images |

## Tests

From the `FtcRobotController/` folder:

```
.\gradlew.bat :TeamCode:testDebugUnitTest      # Windows
./gradlew :TeamCode:testDebugUnitTest          # macOS and Linux
```

The tests run on a plain JVM with no robot, using [SimLoop](https://github.com/Horizon-36596/simloop) for fake hardware. They cover config clamping and the JSON round trip, the dashboard's HTTP server and live view stream, both camera sources run through the OpMode, the tag library that keeps every tag of a hive cell separate, and the tag size patcher against realistic pipeline files.

The tests start the dashboard server, so stop any running OpMode or other program that holds ports 8080 to 8089 first.
