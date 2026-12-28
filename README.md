# Derek Li

When a turn feels off, I replay the video and compare my stick inputs with the gyro trace. I wrote two Mac apps for that.

[The Sky on My Desk](https://aerocrafter.me/portfolio/) · [FPV downloads](https://aerocrafter.me/projects/analogrx) · [Merged pull requests](https://github.com/search?q=author%3AAeroCrafter+is%3Apr+is%3Amerged+is%3Apublic+-user%3AAeroCrafter&type=pullrequests)

## Try a tool

**[Checkrift](https://github.com/AeroCrafter/Checkrift)** · 13 GitHub Actions jobs failed. How many failed at the test step? In this example all 13 first failed during packaging. Three other jobs had no `Run tests` step at all.

[Explore the matrix](https://aerocrafter.github.io/Checkrift/#packaging) · [中文演示](https://aerocrafter.github.io/Checkrift/#packaging-zh) · [Read the report](https://github.com/AeroCrafter/Checkrift/blob/main/examples/packaging.md)

| I want to… | Start here |
| --- | --- |
| Dim an external monitor without dimming my MacBook | [BrightSync](https://github.com/AeroCrafter/BrightSync) · [Mac download](https://github.com/AeroCrafter/BrightSync/releases/latest) |
| See how fast local AI logs grow on my Mac | [SSD Write Guard](https://github.com/AeroCrafter/ssd-write-guard) · [Dashboard preview](https://aerocrafter.github.io/ssd-write-guard/) |
| Use an iPhone as a Mac trackpad or an iPad as a keyboard | [TouchLink](https://github.com/AeroCrafter/TouchLink#build) · USB or Wi-Fi |
| Track study sessions on an iPad | [Focus Clock](https://github.com/AeroCrafter/iPad-Focus-Clock#build) · iPadOS 26 |
| Read a Logitech mouse and receiver over USB | [Logi Mouse](https://github.com/AeroCrafter/Logi-Mouse#what-the-device-reported) · G304 X LIGHTSPEED |

## FPV on a Mac

| [Goggles Toolkit](https://github.com/AeroCrafter/Goggles3-Toolkit) | [PID Lab](https://github.com/AeroCrafter/PIDLab) |
| :--- | :--- |
| [![Goggles Toolkit showing Mac display sharing controls](https://raw.githubusercontent.com/AeroCrafter/Goggles3-Toolkit/2755bf8723ce239547a2d8bd8c739a179f3b21cc/docs/screenshots/share-dark.png)](https://github.com/AeroCrafter/Goggles3-Toolkit) | [![PID Lab plotting a Betaflight Blackbox log](https://raw.githubusercontent.com/AeroCrafter/PIDLab/96643f466caeb402934b0b137bfe81a861b879dd/docs/screenshots/analyzer.jpg)](https://github.com/AeroCrafter/PIDLab) |
| Watch and record a DJI Goggles 3 feed on macOS. Screen sharing and N3 support are experimental. | Read Betaflight Blackbox logs, plot gyro noise and measure how quickly the quad responds to a stick input. |
| [MP4 recorder](https://github.com/AeroCrafter/Goggles3-Toolkit/blob/main/Sources/GogglesVideo/VideoRecorder.swift) · [Recording tests](https://github.com/AeroCrafter/Goggles3-Toolkit/blob/main/Tests/GogglesVideoTests/VideoRecorderTests.swift) | [Log parser](https://github.com/AeroCrafter/PIDLab/blob/main/Sources/PIDLab/Blackbox/BlackboxParser.swift) · [Sample rate tests](https://github.com/AeroCrafter/PIDLab/blob/main/Tests/PIDLabTests/BlackboxParserTests.swift) |

[Analog RX compatibility](https://github.com/AeroCrafter/analog-rx#requirements) · [All nine projects as JSON](projects.json)

## Open source contributions

- **[Thaw](https://github.com/thaw-app/Thaw/pull/1894)** · Reused a snapshot of menu bar positions. The restore test now reads the table twice instead of three times.
- **[Screenshotter](https://github.com/teamsnaptiva/screenshotter/pull/22)** · Added six callout stamps to the toolbar and inspector.
- **[Linden](https://github.com/gonokie/linden/pull/81)** · Made time-based rules run even when the watched folder stays quiet.

<details>
<summary>MapLibre Native · How I tested which building should be in front</summary>

In [my proposed rendering test](https://github.com/maplibre/maplibre-native/pull/5290), two buildings sit in adjacent map tiles. At a 50° pitch, the blue roof should cover part of the orange wall.

| Expected on Metal | Draw priorities disabled | Changed pixels |
| :---: | :---: | :---: |
| ![Blue roof in front of the orange wall](assets/maplibre/expected.png) | ![Orange wall obscuring the roof](assets/maplibre/counterexample.png) | ![Difference in red along the roof](assets/maplibre/diff.png) |

The test passed three times on macOS with Metal. Disabling draw priorities changed 7,068 of the 65,536 pixels.

</details>
