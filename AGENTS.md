# How to Build Inclinometer?

SportWatch codelab that turns the accelerometer into an inclinometer. One page draws a round dial on a `canvas`: tick marks every 15 degrees, 0-45-90-45 labels, a red needle and the tilt angle in degrees. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

> **Known issue:** the UI is drawn with the Canvas component. It runs as expected on the SportWatch emulator, but Canvas rendering does not work reliably on physical SportWatch devices.

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, `apiType: "faMode"`). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | compatible 4.0.0(10), target 6.0.1(21) (`build-profile.json5`) |
| System modules | `@system.sensor` (`subscribeAccelerometer`, `unsubscribeAccelerometer`) |
| Permissions | `ohos.permission.ACCELEROMETER` |
| Tested on | Huawei Watch GT 4/5/6, GT 5/6 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate (supported devices listed in the README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list, permissions |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Sensor subscription, angle calculation and all canvas drawing |
| `entry/src/main/js/MainAbility/pages/index/index.hml`, `index.css` | A single full-screen `canvas` (454 x 454 px) |

## How the dial works

- Angle: `atan2(y, z)` in degrees, from -180 to 180.
- `drawStatic()` clears the canvas and draws bezel, ticks and labels; `drawDynamic()` draws the needle and the number. Always call them in that order, because the static pass is what erases the old needle.
- Redraws are limited to one every 2 seconds (`lastDrawTime`), although `currentAngle` changes with every sensor event.
- Zero degrees is on the left side of the dial (`angleOffset = 180`) and angles grow clockwise.
- `canvasW`, `canvasH` and the radii are fixed for a 454 px round screen; change them together with `index.css`.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. Use the SportWatch emulator to check the canvas drawing. The Previewer has no sensor data.
3. `signingConfigs` in `build-profile.json5` is empty. Configure signing locally before installing on a watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
4. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools. The repo has no automated tests.

## Conventions

- Lite JS only: `@system.*` modules, no `@kit.*` or `@ohos.*` imports, no ArkUI components.
- Unsubscribe the accelerometer in `onDestroy`; the subscription keeps the sensor running.
- Keep the README "Known issue" note right below the index note.
- Write "SportWatch" in this repo. Keep `liteWearable` in `config.json` and the bundle name as they are: they are identifiers.
- Write "HarmonyOS" with no suffix or other spelling.
- The first line of `README.md` is the catalog index note; keep it first.
- How-to titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
