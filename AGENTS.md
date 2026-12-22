# SwimStatistics

Smart wearable (HarmonyOS watch) swim tracker. A Lottie splash (5 s) leads to the tracker page, which counts strokes from accelerometer peaks (x/y magnitude above 2, at least 800 ms apart), estimates distance from the peak size, and shows time, strokes, distance and speed. Start also starts a continuous background task; Save stores the session in a relational database; the history page lists saved sessions with swipe-to-delete and seeds seven mock records when the table is empty. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a builder route map (`navPathStack`) |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Sensor (`@ohos.sensor` accelerometer), Background Tasks (`@ohos.resourceschedule.backgroundTaskManager`, `DATA_TRANSFER` mode), Ability Kit (`wantAgent`), ArkData (`relationalStore`), Performance Analysis Kit (`hilog`) |
| Third-party | `@ohos/lottie` (`^2.0.25` root, `^2.0.0` in `entry`) for the splash animation `rawfile/swimmer.json` |
| Permissions | `ohos.permission.ACCELEROMETER`, `ohos.permission.KEEP_BACKGROUND_RUNNING`; ability `backgroundModes: ["dataTransfer"]` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/SplashPage.ets` | Entry page, `Navigation` root and route map (`Index`, `HistoryPage`, `DetailPage`) |
| `entry/src/main/ets/pages/Index.ets` | Tracker: timer, accelerometer, background task, save |
| `entry/src/main/ets/pages/HistoryPage.ets` | Saved sessions, mock seeding, delete |
| `entry/src/main/ets/pages/DetailPage.ets` | Template placeholder ("Hello World"), never navigated to |
| `entry/src/main/ets/database/DatabaseHelper.ets` | Singleton RDB store `SwimTrackerDB.db` (S1): init, insert, query, update, delete, clear |
| `entry/src/main/ets/model/SwimRecord.ets` | Record class and `swim_records` table schema |
| `entry/src/main/ets/animation/LottieAnimation.ets` | Canvas-based Lottie player |
| `entry/src/main/resources/rawfile/icons/` | SVG icons for the history cards |

## Data model

- `SwimRecord(date, strokes, distance, duration, id?)`; `duration` is in minutes and `timestamp` is set to `Date.now()` in the constructor. History orders by `timestamp` descending.
- Dates are stored as display strings (`toLocaleString('tr-TR')` for new records).

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` and fetches Lottie.
2. Signing: `signingConfigs` is empty; use automatic signing or a profile with the watch UDID.
3. Build: `hvigorw assembleHap --mode module -p product=default`.
4. Stroke counting needs a physical watch: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Stop the interval, `sensor.off(ACCELEROMETER)` and `stopBackgroundRunning` together whenever tracking stops.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
