# CalmYoga

Smart watch yoga companion with 11 poses. Training mode is an `ArcSwiper` of pose illustrations that the digital crown can page through; session mode runs the poses in order with a `TextTimer` per pose (20 to 40 s each), vibrates at every transition and, at the end, writes a "Yoga: Daily Routine" event to the calendar. The home screen shows a weekly streak counted from those calendar events over a blurred background. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder (`HomePage`, `TrainingPage`, `YogaPage`) |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`, no `targetSdkVersion`) |
| Kits | Calendar Kit (`calendarManager`), Sensor Service Kit through `@ohos.vibrator`, ArkUI (`ArcSwiper`, `onDigitalCrown`, `TextTimer`), Image Kit and ArkGraphics 2D (`effectKit` blur), Ability Kit (`abilityAccessCtrl`), Core File Kit (backup extension), Performance Analysis Kit |
| Permissions | `ohos.permission.VIBRATE`, `ohos.permission.READ_CALENDAR`, `ohos.permission.WRITE_CALENDAR` (the two calendar permissions are requested at runtime in `EntryAbility`) |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Requests the calendar permissions before loading the page; on success stores a `CalendarManager` in `AppStorage` (`calendarMgr`) |
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host with `HomePage` as root |
| `entry/src/main/ets/pages/HomePage.ets` | Blurred `rawfile/yoga_bg.png` background, weekly streak, Training and Yoga buttons |
| `entry/src/main/ets/pages/TrainingPage.ets` | `ArcSwiper` with `ArcDotIndicator`; crown rotation accumulates `event.degree` and pages after `CROWN_SENSITIVITY` |
| `entry/src/main/ets/pages/YogaPage.ets` | Guided session: per-pose countdown, haptic on transition, calendar event at the end |
| `entry/src/main/ets/model/YogaModel.ets` | `YOGA_TRAINING`: title, seconds, training image and session image per pose |
| `entry/src/main/ets/services/CalendarService.ets` | Default calendar; `addSession` (30-minute event, 15-minute reminder, `SPORTS_EXERCISE` service), `getWeeklyStreak` (distinct days with "Yoga" events in the last 7 days) |
| `entry/src/main/ets/services/HapticService.ets` | Vibration patterns (`dot`, `dash`, `ok`, `nok`) |
| `entry/src/main/ets/utils/ImageBlur.ets` | `effectKit` blur on a decoded `PixelMap` |
| `entry/src/main/resources/base/media/` | Pose photos (`*.JPG`) and session illustrations (`*_yoga.png`) |

## Before it runs

- Grant the calendar permissions on first launch. If they are denied, `calendarMgr` is never set: the streak shows 0 and sessions are not recorded, without an error on screen.
- The streak counts any calendar event whose title contains "Yoga" in the last 7 days, not only events written by this app.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch; the crown and vibration need a real device. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- A new pose needs both images in `resources/base/media` and an entry in `YOGA_TRAINING`.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
