<div align="center">

# AlarmNest

**用嵌套闹钟把时间管理做得更轻松**

[English](README.md) · [中文](README.zh-CN.md)

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.0-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material3-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Android](https://img.shields.io/badge/Android-API%2031%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com)
[![Room](https://img.shields.io/badge/Room-2.6.1-FF6F00?style=flat-square)](https://developer.android.com/training/data-storage/room)
[![Course](https://img.shields.io/badge/CUHK-CSCI3310%202024--2025%20R2-0033A0?style=flat-square)](https://www.cse.cuhk.edu.hk)

[概览](#概览) · [功能](#功能) · [开始使用](#开始使用) · [架构](#架构) · [使用说明](#使用说明)

</div>

AlarmNest 把闹钟从「响一下就完事」做成更友好的日程助手：主闹钟 / 子闹钟嵌套、更难随手关掉的起床挑战，以及即便退出界面也能准时触发的系统级调度。

本仓库是香港中文大学 **CSCI3310 Mobile Computing & Application Development（2024–2025 R2）** Group 20 的课程项目。

> [!NOTE]
> 当前代码快照聚焦闹钟核心（增删改查、精确调度、通知）、Room 持久化（含嵌套闹钟表结构）、运行时权限，以及 20 步步行挑战。[Phase II 报告](./AlarmNest%20-%20CSCI3310%20Project%20Phase%20II%20Report.pdf) 中的定位闹钟、大模型推荐、自定义铃声等能力已在数据模型中预留，但尚未在本目录中接入。

## 概览

零散提醒很容易漏，单次响铃也很容易被贪睡掉。AlarmNest 把时间当成一小段计划，而不是一次铃声：

- **主闹钟**对应真正关心的事件（例如 8:00 出门）。
- **子闹钟**相对该事件做分钟偏移（例如提前 30 分钟收拾、提前 10 分钟锁门），主时间一改，子闹钟跟着走。
- 闹钟触发走系统 `AlarmManager`，界面进程被杀掉后仍可投递；`BroadcastReceiver` 弹出高优先级通知。
- 可选的 **走路关闭** 使用 `TYPE_STEP_DETECTOR`，走满 20 步才算完成挑战。

```mermaid
flowchart LR
  UI["Compose UI<br/>MainActivity"] --> Facade["AlarmDatabaseFacade"]
  Facade --> Repo["AlarmRepository"]
  Repo --> Room[("Room / SQLite<br/>alarms + sub_alarms")]
  UI --> Perm["AlarmPermission"]
  UI --> AM["AlarmManager<br/>setAlarmClock"]
  AM --> Rx["AlarmReceiver"]
  Rx --> N["通知"]
  UI --> Step["StepSensor"]
```

## 功能

- **闹钟列表 CRUD** — 在 Compose 界面中添加、编辑、启用/禁用、删除闹钟。
- **重复规则** — 仅一次、每天、工作日、周末、每周、每月、每年，或自定义星期。
- **精确调度** — `AlarmManager.setAlarmClock`，通过 `PendingIntent` 交给 `AlarmReceiver`。
- **高优先级通知** — 独立通知渠道、震动，并在系统允许时绕过勿扰。
- **Room 持久化** — WAL 日志、外键、索引、维护任务与文件备份辅助方法。
- **嵌套闹钟表结构** — `SubAlarm` 以分钟偏移关联父闹钟（`ON DELETE CASCADE`）。
- **步行挑战** — 屏幕显示剩余步数，目标 20 步。
- **引导式权限** — 精确闹钟、通知（API 33+）、存储；被拒绝时引导到系统设置。

关闭方式（`NO_ALARM`、`TEXT_ALARM`、`WALK_ALARM`、`CHECKLIST_ALARM`）与触发方式（`TIME`、`LOCATION`）会写入每条闹钟。界面目前可以选择关闭类型；本快照中真正跑起来的挑战是计步器。

## 开始使用

### 环境要求

| 项目 | 版本 / 说明 |
| --- | --- |
| Android Studio | Meerkat \| 2024.3.1 Patch 1 或更新 |
| JDK | 11（`jvmTarget` / `sourceCompatibility`） |
| Gradle | 8.10.2（Wrapper） |
| Android Gradle Plugin | 8.8.2 |
| minSdk / targetSdk / compileSdk | 31 / 33 / 35 |
| 设备 | 带 Google Play 的真机或模拟器；计步传感器可选 |

课程开发时使用的测试设备是 **Medium Phone** 模拟器，系统为 **Android 16（Baklava）**，arm64，并启用 Google Play。

### 构建与运行

1. 克隆仓库并用 Android Studio 打开：

   ```bash
   git clone https://github.com/MayaCHEN-github/AlarmNest.git
   ```

2. 等待 Gradle 同步完成（`gradle-8.10.2`，KSP `2.0.21-1.0.27`）。
3. 连接满足 `minSdk 31` 的设备，或启动模拟器。
4. 运行 `app` 配置。

也可以在命令行打包：

```bash
./gradlew :app:assembleDebug
```

> [!IMPORTANT]
> 首次启动会申请 **精确闹钟**、**通知** 和 **存储**（Android 11+ 还会请求「所有文件访问」）。授权后请回到应用。只有 `canScheduleExactAlarms()` 为 true 时才会真正写入系统闹钟。

> [!WARNING]
> 手机重启后，系统会清空 `PendingIntent` 闹钟。请重新打开一次 AlarmNest，以便恢复调度。

## 架构

```text
app/src/main/java/edu/cuhk/csci3310/csci3310project/
├── MainActivity.kt              # 单 Activity 宿主、权限对话框、主界面
├── alarm/
│   ├── AlarmManager.kt          # 下次触发时间计算 + setAlarmClock
│   ├── AlarmReceiver.kt         # BroadcastReceiver → 通知
│   ├── AlarmPermission.kt       # 运行时权限流程
│   ├── Test.kt                  # 闹钟列表 / 编辑 Compose UI
│   └── storage/
│       ├── AlarmEntities.kt     # Alarm、SubAlarm、枚举
│       ├── AlarmDao.kt          # Room DAO
│       ├── AlarmDatabase.kt     # WAL、回调、备份 / 维护
│       ├── AlarmRepository.kt   # 实体辅助方法
│       └── AlarmDatabaseFacade.kt
├── sensor/
│   ├── StepSensor.kt            # TYPE_STEP_DETECTOR 监听
│   └── StepCounterUI.kt         # 剩余步数 UI
└── ui/theme/                    # Material 3 主题
```

## 权限

在 `AndroidManifest.xml` 中声明：

| 权限 | 用途 |
| --- | --- |
| `SCHEDULE_EXACT_ALARM` | 精确 `AlarmManager` 闹钟 |
| `POST_NOTIFICATIONS` | Android 13+ 闹钟通知 |
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | 旧系统上的闹钟备份文件 |
| `MANAGE_EXTERNAL_STORAGE` | Android 11+ 完整存储访问 |
| `ACTIVITY_RECOGNITION` | 步行挑战所需的计步传感器 |

`android.hardware.sensor.stepdetector` 声明为 **非必需**，没有该传感器的设备仍可安装。

## 使用说明

<div align="center">
  <img width="800" alt="AlarmNest 界面流程" src="https://github.com/user-attachments/assets/3e6c796a-4be5-400d-a02b-bc06bd210a98" />
</div>

1. **首次启动授权**。若系统跳转到设置页，授权后请再打开一次应用。
2. **添加闹钟**：点击「添加闹钟」并选择时间。新建闹钟默认为一次性、按时间触发。
3. **编辑**已有卡片可改时间、标签、重复规则、自定义星期和关闭方式；用开关启用或禁用；点「删除」移除。
4. **到达设定时间**后，即使界面不在前台，`AlarmReceiver` 也会发出高优先级通知（「到设定的时间了！」）。
5. **步行挑战**：屏幕上方显示剩余步数（目标 20）。在带计步传感器的设备上走动，直到出现 **Well done!**。

### 重复类型

| `RepeatType` | 行为 |
| --- | --- |
| `ONCE` | 在下一个匹配时刻触发；若时间已过则跳过 |
| `DAILY` | 每天 |
| `WEEKDAYS` / `WEEKENDS` | 周一至周五 / 周六与周日 |
| `WEEKLY` / `CUSTOM` | 由 `customDays` 编码星期（例如 `1,3,5`） |
| `MONTHLY` / `YEARLY` | `dayOfMonth` / `month` + `dayOfMonth` |

## 技术栈

- Kotlin 2.0 + Jetpack Compose（Material 3，Android 12+ 支持动态取色）
- AndroidX Room 2.6.1，配合 KSP
- `AlarmManager` / `AlarmClockInfo` + `BroadcastReceiver`
- Android Sensor API（`TYPE_STEP_DETECTOR`）
- Coroutines + `Flow` 观察闹钟列表

## 相关资料

- [Phase II 项目报告（PDF）](./AlarmNest%20-%20CSCI3310%20Project%20Phase%20II%20Report.pdf)
- [Jetpack Compose](https://developer.android.com/compose)
- [精确闹钟调度](https://developer.android.com/develop/background-work/services/alarms/schedule)
- [Room 持久化库](https://developer.android.com/training/data-storage/room)

## 作者

**陈当归**（[CHEN Danggui](https://github.com/MayaCHEN-github)）— Group 20，CUHK CSCI3310 2024–2025 R2。
