> **Note:** To access all shared projects, get information about environment setup, and view other guides, please visit [Explore-In-HMOS Index](https://github.com/Explore-In-HMOS/hmos-index).
>
> **Catalog:** See this project with related samples on the [catalog website](https://explore-in-hmos.github.io/projects/sportwatch-how-to-build-inclinometer/), or [browse all samples](https://explore-in-hmos.github.io/). New here? Read the [introduction article](https://medium.com/huawei-developers/600-open-source-samples-for-building-harmonyos-apps-24bbb370caf6).

> **Known issue:** This app renders its UI with the Canvas component. It has been tested and runs as expected on the SportWatch emulator, but Canvas rendering does not work reliably on physical SportWatch devices.

# How to Build Inclinometer?

A real-time inclinometer built for Huawei Sport Watches.

# Preview

<div>
 <img src="./screenshots/ss1.png" alt="Screen 1" width="24%"/>
</div>

# Use Cases

- Live tilt measurement using the device's accelerometer
- Analog dial display rendered on <canvas>, with tick marks and mirrored 0-45-90 degree labels
- Rotating needle that tracks the current tilt angle in real time

# Technology

## Stack

- **Languages**: JS
- **Frameworks**: HarmonyOS SDK 4.0.0(10)
- **Tools**: DevEco Studio Vers 6.0.1(21)

# Directory Structure

```
entry/src/main/js/MainAbility
│
├── pages/
│   ├── index.css
│   ├── index.hml
│   └── index.js
│
├── FileService.js
│
├── i18n/
│   ├── en-US.json
│   └── zh-CN.json
│
└── app.js
```

# Constraints and Restrictions

## Supported Devices

- Huawei Sport (Lite) Watch GT 4/5/6
- Huawei Sport (Lite) GT5/6 Pro
- Huawei Sport (Lite) Fit 3/4
- Huawei Sport (Lite) D2
- Huawei Sport (Lite) Ultimate

# License

**How to Build Inclinometer?** is distributed under the terms of the MIT License
See the [LICENSE](./LICENSE) for more information.