<div align="center">

# AlarmNest

**Smart nested alarms for easier time management**

[English](README.md) · [中文](README.zh-CN.md)

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.0-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material3-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Android](https://img.shields.io/badge/Android-API%2031%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com)
[![Room](https://img.shields.io/badge/Room-2.6.1-FF6F00?style=flat-square)](https://developer.android.com/training/data-storage/room)
[![Course](https://img.shields.io/badge/CUHK-CSCI3310%202024--2025%20R2-0033A0?style=flat-square)](https://www.cse.cuhk.edu.hk)

[Overview](#overview) · [Features](#features) · [Getting started](#getting-started) · [Architecture](#architecture) · [Usage](#usage)

</div>

AlarmNest reimagines the alarm clock as a friendlier planning assistant: nested main/sub-alarms, harder-to-dismiss wake-up challenges, and a Room-backed schedule that still fires after the app is closed.

This repository is the Group 20 course project for **CUHK CSCI3310 — Mobile Computing & Application Development (2024–2025 R2)**.

> [!NOTE]
> The current snapshot focuses on the alarm core (CRUD, exact scheduling, notifications), Room persistence (including the nested-alarm schema), runtime permissions, and a 20-step walking challenge. Location, LLM recommendation, and custom ringtone flows described in the [Phase II report](./AlarmNest%20-%20CSCI3310%20Project%20Phase%20II%20Report.pdf) are designed in the data model but are not wired in this tree.

## Overview

Scattered reminders are easy to miss, and a single buzz is easy to snooze. AlarmNest treats time as a small plan rather than a single ring:

- A **main alarm** is the event you care about (for example, leaving home at 8:00).
- **Sub-alarms** are offset from that event (for example, −30 min pack bag, −10 min lock the door) and stay attached when the main time changes.
- When an alarm fires, the system `AlarmManager` still delivers it even if the UI process is gone; a `BroadcastReceiver` shows a high-priority notification.
- Optional **walk-to-dismiss** uses `TYPE_STEP_DETECTOR` so you have to take 20 steps before the challenge completes.

```mermaid
flowchart LR
  UI["Compose UI<br/>MainActivity"] --> Facade["AlarmDatabaseFacade"]
  Facade --> Repo["AlarmRepository"]
  Repo --> Room[("Room / SQLite<br/>alarms + sub_alarms")]
  UI --> Perm["AlarmPermission"]
  UI --> AM["AlarmManager<br/>setAlarmClock"]
  AM --> Rx["AlarmReceiver"]
  Rx --> N["Notification"]
  UI --> Step["StepSensor"]
```

## Features

- **Alarm list with CRUD** — add, edit, enable/disable, and delete alarms from a Compose screen.
- **Repeat rules** — once, daily, weekdays, weekends, weekly, monthly, yearly, or custom weekdays.
- **Exact scheduling** — `AlarmManager.setAlarmClock` plus `PendingIntent` to `AlarmReceiver`.
- **High-priority notifications** — dedicated channel, vibration, Do-Not-Disturb bypass where allowed.
- **Room persistence** — WAL journal, foreign keys, indexes, maintenance, and file backup helpers.
- **Nested-alarm schema** — `SubAlarm` rows store a minute offset from a parent alarm (`ON DELETE CASCADE`).
- **Walk challenge** — on-screen remaining-step counter targeting 20 steps.
- **Guided permissions** — exact alarm, notifications (API 33+), and storage, with a fallback settings dialog.

Dismiss modes (`NO_ALARM`, `TEXT_ALARM`, `WALK_ALARM`, `CHECKLIST_ALARM`) and trigger types (`TIME`, `LOCATION`) are stored on each alarm. The UI currently lets you pick a dismiss type; the live challenge in this snapshot is the step counter.

## Getting started

### Requirements

| Item | Version / note |
| --- | --- |
| Android Studio | Meerkat \| 2024.3.1 Patch 1 or newer |
| JDK | 11 (`jvmTarget` / `sourceCompatibility`) |
| Gradle | 8.10.2 (wrapper) |
| Android Gradle Plugin | 8.8.2 |
| minSdk / targetSdk / compileSdk | 31 / 33 / 35 |
| Device | Physical device or emulator with Google Play; step detector is optional |

The development target used in the course was a **Medium Phone** emulator on **Android 16 ("Baklava")**, arm64, with Google Play.

### Build and run

1. Clone the repository and open it in Android Studio:

   ```bash
   git clone https://github.com/MayaCHEN-github/AlarmNest.git
   ```

2. Let Gradle sync (`gradle-8.10.2`, KSP `2.0.21-1.0.27`).
3. Connect a device (or start an emulator) that meets `minSdk 31`.
4. Run the `app` configuration.

You can also assemble from the command line:

```bash
./gradlew :app:assembleDebug
```

> [!IMPORTANT]
> First launch requests **exact alarm**, **notifications**, and **storage** (including All files access on Android 11+). Grant them, then return to the app. Exact alarms will not be scheduled until `canScheduleExactAlarms()` is true.

> [!WARNING]
> After a device reboot, `PendingIntent` alarms are cleared by the system. Open AlarmNest once so schedules can be restored.

## Project structure

```text
app/src/main/java/edu/cuhk/csci3310/csci3310project/
├── MainActivity.kt              # Single-activity host, permission dialog, screen layout
├── alarm/
│   ├── AlarmManager.kt          # Next-trigger calculation + setAlarmClock
│   ├── AlarmReceiver.kt         # BroadcastReceiver → notification
│   ├── AlarmPermission.kt       # Runtime permission flow
│   ├── Test.kt                  # Alarm list / editor Compose UI
│   └── storage/
│       ├── AlarmEntities.kt     # Alarm, SubAlarm, enums
│       ├── AlarmDao.kt          # Room DAOs
│       ├── AlarmDatabase.kt     # WAL, callbacks, backup / maintenance
│       ├── AlarmRepository.kt   # Entity helpers
│       └── AlarmDatabaseFacade.kt
├── sensor/
│   ├── StepSensor.kt            # TYPE_STEP_DETECTOR listener
│   └── StepCounterUI.kt         # Remaining-step UI
└── ui/theme/                    # Material 3 theme
```

## Permissions

Declared in `AndroidManifest.xml`:

| Permission | Why |
| --- | --- |
| `SCHEDULE_EXACT_ALARM` | Precise `AlarmManager` clocks |
| `POST_NOTIFICATIONS` | Alarm notifications on Android 13+ |
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | Alarm backup files on older APIs |
| `MANAGE_EXTERNAL_STORAGE` | Full-disk access on Android 11+ |
| `ACTIVITY_RECOGNITION` | Step detector for the walk challenge |

`android.hardware.sensor.stepdetector` is declared as **optional**, so the app still installs on devices without that sensor.

## Usage

<div align="center">
  <img width="800" alt="AlarmNest layout flow" src="https://github.com/user-attachments/assets/3e6c796a-4be5-400d-a02b-bc06bd210a98" />
</div>

1. **Grant permissions** on first launch, then reopen the app if the system sent you to Settings.
2. **Add an alarm** with the 添加闹钟 button and pick a time. New alarms default to a one-shot time trigger.
3. **Edit** an existing card to change time, label, repeat rule, custom weekdays, and dismiss type; **toggle** to enable or disable; **delete** to remove it.
4. **When time is reached**, `AlarmReceiver` posts a high-priority notification (`到设定的时间了！`) even if the activity is not in the foreground.
5. **Walk challenge**: the top of the screen shows remaining steps (target 20). On a device with a step detector, walk until it reads **Well done!**

### Repeat types

| `RepeatType` | Behavior |
| --- | --- |
| `ONCE` | Fire at the next matching clock time; skip if already past |
| `DAILY` | Every day |
| `WEEKDAYS` / `WEEKENDS` | Monday–Friday / Saturday–Sunday |
| `WEEKLY` / `CUSTOM` | Days encoded in `customDays` (for example `1,3,5`) |
| `MONTHLY` / `YEARLY` | `dayOfMonth` / `month` + `dayOfMonth` |

## Tech stack

- Kotlin 2.0 + Jetpack Compose (Material 3, dynamic color on Android 12+)
- AndroidX Room 2.6.1 with KSP
- `AlarmManager` / `AlarmClockInfo` + `BroadcastReceiver`
- Android Sensor API (`TYPE_STEP_DETECTOR`)
- Coroutines + `Flow` for live alarm lists

## Resources

- [Phase II project report (PDF)](./AlarmNest%20-%20CSCI3310%20Project%20Phase%20II%20Report.pdf)
- [Jetpack Compose](https://developer.android.com/compose)
- [Schedule exact alarms](https://developer.android.com/develop/background-work/services/alarms/schedule)
- [Room persistence library](https://developer.android.com/training/data-storage/room)

## Author

**CHEN Danggui** ([@MayaCHEN-github](https://github.com/MayaCHEN-github)) — Group 20, CUHK CSCI3310 2024–2025 R2.
