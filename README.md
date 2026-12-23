# Honda e:NS1 head unit launcher

A personal home screen for the head unit of a Honda e:NS1, built as a hobby project. This repository only
describes the project and its progress; the source is kept private for now.

## What it does

- **Car window as the home screen:** a 3D model of the car with a side menu (Status, Battery, Trip, Climate,
  Car log, Apps, Settings). Swipe the car to turn it.
- **Battery pages:** charge, range, pack voltage and power, 12 V battery, the charge history of the last 24 hours,
  and a live view of every cell and temperature sensor.
- **Car log:** records driving and charging data on the unit and shows it as charts.
- **Navigation hints on the instrument cluster** while a navigation app is guiding.
- **App grid:** all installed apps with favourites, day and night styles, and edge gestures.

## Phone app

An Android app (Android 8 or newer) that shows the car's charge, range, doors and climate, and wakes the car with a
text message. It needs the launcher in the car and Tailscale on the phone.
[Download the latest version](https://github.com/solevi/honda-launcher/releases/latest/download/ens1-phone.apk)
([release notes](https://github.com/solevi/honda-launcher/releases/latest)).

## Changelog

| Version | Date | Changes |
|---|---|---|
| 0.9.58 | 2026-11-11 | The home screen is now the car window: 3D car, sliding menu, Battery overview and battery cell details. The app grid moves to the Apps page. |
| 0.9.5x | 2026-11 | Faster battery power readings, live battery cell data, chart improvements, day and night styles. |
| 0.9.x | 2026-11 | Car data logger and charts, navigation hints on the instrument cluster, edge gestures, launcher settings. |
| 0.5 | 2026-11-01 | App grid fixes, car navigation bar support. |
| 0.3 | 2026-10-17 | First version: app grid launcher with self-update. |

## Status

Personal project, not affiliated with Honda. Not intended for other cars or units.
