# Innerwave - [Smart-Wearable]

Fitness and health tracker for the smart wearable (HarmonyOS watch). A horizontal `ArcSwiper` holds three areas: a menu (settings, sound volume, about), a tracker (live heart rate from the heart rate sensor, daily and weekly step cards, a step goal editor) and a training list (`ArcList`) with detail, timer and result pages. The training list can be replaced by trainings sent from a phone app over Wear Engine P2P; otherwise it shows built-in mock data. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; `ArcSwiper`, `ArcList`, `Navigation` with a route map |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Sensor Service Kit (`sensor` heart rate, also via `@ohos.sensor`), Wear Engine (`@kit.WearEngine` P2P), Media Kit (`@ohos.multimedia.media` AVPlayer), Audio Kit, `@ohos.vibrator`, Ability Kit (`abilityAccessCtrl`) |
| Permissions | `ohos.permission.READ_HEALTH_DATA` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Root `ArcSwiper`: `MenuSwiper`, `TrackerSwiperView`, `TrainingView` |
| `entry/src/main/ets/pages/Tracker/` | Hub (heart rate, permission request), daily, weekly and goal views |
| `entry/src/main/ets/pages/Training/` | Training list, detail, timer, result (plays `congrats_music.mp3`), exercise background |
| `entry/src/main/ets/pages/Menu/`, `pages/Settings/` | Menu, about, settings and sound volume |
| `entry/src/main/ets/services/WearEngineService.ets` | Wear Engine P2P receiver; parses trainings JSON from the phone |
| `entry/src/main/ets/services/HeartRateService.ets`, `viewmodel/HearthRateViewModel.ets` | Heart rate sensor subscribe/unsubscribe |
| `entry/src/main/ets/services/TrainingMusicService.ets` | `AudioService` AVPlayer wrapper for rawfile MP3s |
| `entry/src/main/ets/services/VibrationService.ets` | Timed vibration at training phase changes |
| `entry/src/main/ets/viewmodel/TrackerViewModel.ets` | Step and goal data (hard-coded values, no step sensor) |
| `entry/src/main/ets/model/TrainingData.ets` | Built-in mock trainings |
| `entry/src/main/resources/base/profile/route_map.json` | `TrainingDetailPage`, `TrainingTimerPage`, `CongratzPage` |
| `entry/src/main/resources/rawfile/` | MP3 files |

## Before it runs

- `TrainingView.ets` sets `phoneBundleName: 'PHONE_BUNDLE_NAME_HERE'` and `phoneFingerprint: 'PHONE_FINGERPRINT_HERE'`. Replace them with the companion phone app's bundle name and signing fingerprint to receive trainings; without them the list stays on mock data ("MOCK" badge).
- Wear Engine needs the app registered for Wear Engine in AppGallery Connect and a paired phone.
- Heart rate needs the `READ_HEALTH_DATA` grant (requested on the tracker hub) and a real watch.

## Phone payload

`WearEngineService` accepts a JSON object with `trainings` or `data`, or a bare array, of `{ name, duration, difficulty, calories, src, exercises: [{ name, duration, src }] }`. All fields are strings; missing ones get defaults.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: the product references `signingConfig: "default"` but `build-profile.json5` has no `signingConfigs`. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Unsubscribe sensors (`sensor.off`) and Wear Engine receivers when a view disappears.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or real phone fingerprints.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
