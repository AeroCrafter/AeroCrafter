# Derek Li

When a turn feels off, I replay the video and compare my stick inputs with the gyro trace. I wrote two Mac apps for that.

[The Sky on My Desk](https://aerocrafter.me/portfolio/) · [FPV downloads](https://aerocrafter.me/projects/analogrx) · [Merged pull requests](https://github.com/search?q=author%3AAeroCrafter+is%3Apr+is%3Amerged+is%3Apublic+-user%3AAeroCrafter&type=pullrequests)

| [Goggles Toolkit](https://github.com/AeroCrafter/Goggles3-Toolkit) | [PID Lab](https://github.com/AeroCrafter/PIDLab) |
| :--- | :--- |
| [![Goggles Toolkit showing Mac display sharing controls](https://raw.githubusercontent.com/AeroCrafter/Goggles3-Toolkit/2755bf8723ce239547a2d8bd8c739a179f3b21cc/docs/screenshots/share-dark.png)](https://github.com/AeroCrafter/Goggles3-Toolkit) | [![PID Lab plotting a Betaflight Blackbox log](https://raw.githubusercontent.com/AeroCrafter/PIDLab/96643f466caeb402934b0b137bfe81a861b879dd/docs/screenshots/analyzer.jpg)](https://github.com/AeroCrafter/PIDLab) |
| Watch and record a DJI Goggles 3 feed on macOS. Screen sharing and N3 support are experimental. | Read Betaflight Blackbox logs, plot gyro noise and measure how quickly the quad responds to a stick input. |
| [MP4 recorder](https://github.com/AeroCrafter/Goggles3-Toolkit/blob/main/Sources/GogglesVideo/VideoRecorder.swift) · [Recording tests](https://github.com/AeroCrafter/Goggles3-Toolkit/blob/main/Tests/GogglesVideoTests/VideoRecorderTests.swift) | [Log parser](https://github.com/AeroCrafter/PIDLab/blob/main/Sources/PIDLab/Blackbox/BlackboxParser.swift) · [Sample rate tests](https://github.com/AeroCrafter/PIDLab/blob/main/Tests/PIDLabTests/BlackboxParserTests.swift) |

## Open source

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

## On my desk

[TouchLink](https://github.com/AeroCrafter/TouchLink) turns an iPhone into a Mac trackpad and an iPad into a keyboard. [SSD Write Guard](https://github.com/AeroCrafter/ssd-write-guard) measures how fast local AI tools write to disk.
