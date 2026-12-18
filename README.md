<div align="center">

# DAYLINE

**Make Your Day Visible.**

*An offline-first Android day planner built around a continuous 24-hour visual timeline.*

![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-Material_3-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Platform](https://img.shields.io/badge/Android-8.0%2B_(API_26%E2%80%9335)-3DDC84?style=flat-square&logo=android&logoColor=white)
![Privacy](https://img.shields.io/badge/Privacy-Offline--First_|_No_Account-0f1b2d?style=flat-square)
![Domain Tests](https://img.shields.io/badge/Domain_Tests-62_Passing-3f8f6b?style=flat-square)

[Website](https://mydayline.github.io/) · [Instagram](https://www.instagram.com/my_dayline/) · [Architecture](docs/ARCHITECTURE.md)

</div>

---

Everything in **DAYLINE** is stored locally on your device. There is no account requirement, no network access, and no analytics. The home screen is an interactive 24-hour timeline showing what you are doing now, what comes next, and how much of your day is still open.

> *Tip: The app name and tagline are configurable by editing `APP_NAME` and `APP_TAGLINE` in `gradle.properties`.*

> **Verification Status — Please Read**
> The sandbox this project was written in cannot reach Google's Maven repository, so the Android `app` module **has not yet been compiled, installed, or run** in this environment. The pure-Kotlin `domain` module (all scheduling, recurrence, parsing, habit, focus, analytics, reminder, and backup logic) **was** compiled and its **62 unit tests passed**. See [Verification](#verification) and [Known Limitations](#known-limitations) for details. A GitHub Actions workflow is included so the first full build and test run is a single push.

---

## Features

| Area | Capabilities |
| :--- | :--- |
| **Timeline** | Vertical 24-hour day with hour/half-hour markers, time-of-day labels, sleep shading, free-time labels, and a live "now" line. Tap a block for details, long-press to drag, resize with handles, tap empty time to create, pinch to zoom (*compact / standard / detailed*), double-tap to reset zoom, and swipe sideways to change days. Overlaps are laid out side by side so nothing is hidden. Every gesture has a button or TalkBack action alternative. |
| **Activities** | Bottom-sheet editor (title, description, date, times, category, colour, repeat, reminder, completion), duplicate, delete, per-day completion, and quick add from text. Repeats: *daily, weekly, weekdays, weekends, custom weekdays, monthly*. Editing or deleting a repeating activity asks whether it applies to that day or the whole series. |
| **Quick Add** | Deterministic on-device parser (no AI service): `"Gym tomorrow at 7 AM for 1 hour"`, `"Read from 9 PM to 9:30 PM"`, `"Team meeting Monday at 10 AM"`, `"Yoga every Tuesday at 6pm"`, `"Dentist on 2027-01-04 at noon"`. |
| **Overview** | Day progress ring, planned vs. free time, completed vs. scheduled count, next activity with countdown, and time breakdown by category. |
| **Calendar** | Day (timeline), week, and month views sharing a single selected date with jump-to-today, date picker, and previous/next navigation. |
| **Habits** | Daily or weekly goals, custom colours, quick tick-off from the habit card or chips above the timeline, streaks, weekly indicators, monthly history heatmap, and completion percentage. |
| **Focus** | Presets (*25 / 45 / 60 min* or custom length), pause/resume/stop, optional activity linking, and a break timer. Stored as timestamps so it survives backgrounding and process death. |
| **Insights** | Day, week, and month analytics from real data: planned time, tracked focus time (kept separate), completion rate, category donut chart, bar charts, completion trend, most scheduled categories, planned-load heatmap, and habit consistency/streaks. |
| **Reminders** | Upcoming, starting now, habit, focus finished, and daily plan notifications. Configurable lead time, permission-aware, de-duplicated by key, and rescheduled after reboot, app update, or time/time-zone changes. |
| **Device Calendar** | Optional read-only import via Android Calendar Provider with per-calendar visibility and de-duplication across synced calendars. Rendered with a dashed outline and never modified. |
| **Data & Backup** | Room database, DataStore settings, versioned JSON export/import with validation, choice between *"add new"* and *"replace everything"*, and delete-all-data control. |
| **Accessibility** | TalkBack descriptions on blocks, rings, and charts; custom accessibility actions for moving/resizing; text-and-icon (not colour-only) category indicators; dynamic font scaling; reduced-motion support; and 48dp minimum touch targets. |

---

## Architecture

DAYLINE follows **Clean Architecture** with **MVVM** and unidirectional data flow. For deeper details, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

```text
domain/   Pure Kotlin/JVM module: models, repository interfaces, and all business rules (no Android imports)
app/
  ├── core/        common, database (Room), datastore, designsystem (Compose), notifications
  ├── data/        mappers and repository implementations
  ├── feature/     onboarding, timeline, activities, calendar, habits, focus, analytics, settings
  ├── navigation/  routes, bottom navigation, root composable
  └── di/          Hilt dependency injection modules
```

Making `domain` a separate Gradle module lets the compiler strictly enforce the architectural boundary and allows all core business logic to be unit-tested on a plain JVM.

---

## Tech Stack

* **Language & UI:** Kotlin 2.0, Jetpack Compose, Material 3, Compose Canvas *(zero third-party chart libraries)*
* **Architecture & Async:** Hilt, Coroutines & Flow, Navigation Compose
* **Persistence & Background:** Room, DataStore, WorkManager, `AlarmManager` (exact reminders), Calendar Provider
* **Build & Testing:** Gradle Kotlin DSL (Version Catalog), JUnit 4, MockK, Compose UI Test, Hilt Testing

---

## Getting Started

### Prerequisites
* **JDK 17**
* **Android SDK 35** (platform and build-tools)
* **Android Studio Ladybug** or newer *(or command line)*

### Setup
1. Open the `dayline` folder in Android Studio, or create `local.properties` with:
   ```properties
   sdk.dir=/path/to/Android/Sdk
   ```
2. Let Gradle sync (Gradle `8.11.1` downloads automatically via the wrapper).

### Build & Install
```bash
./gradlew :app:assembleDebug        # Output: app/build/outputs/apk/debug/
./gradlew :app:installDebug         # Install on a connected device or emulator
```

### Run Tests
```bash
./gradlew :domain:test :app:testDebugUnitTest      # JVM unit tests
./gradlew :app:connectedDebugAndroidTest           # Room integration + Compose UI tests (API 26+)
```

> **Android 13+ UI Tests:** Run the following command before running instrumented tests (the CI workflow does this automatically) so onboarding tests aren't interrupted by the system permission dialog:
> ```bash
> adb shell pm grant app.dayline android.permission.POST_NOTIFICATIONS
> ```

**Test coverage includes:** activity creation & validation, durations, recurrence (leap-year month ends & DST), timeline positioning, overlap layout, midnight-crossing activities, DST day lengths (23h / 25h), habit streaks, focus timer state, analytics, reminder planning & de-duplication, backup round-trip & invalid file rejection, Room queries/cascades/transactions, onboarding, editing/changing days, theme switching, and focus sessions.

---

## Verification

| Component | Status |
| :--- | :--- |
| `domain` module compilation | Passed in sandbox with Kotlin `2.0.21` compiler |
| `domain` unit tests (62) | **Run & passing** in sandbox |
| `app` Kotlin source parsing | Syntax-checked with Kotlin compiler *(symbols not resolved)* |
| `app` compilation, lint, APK | **Not run** *(sandbox network blocked)* |
| `app` unit, Room, & UI tests | Written, not yet run |
| Physical device testing | Not yet done |

*Note: Expect to fix a small number of compile errors on the very first Android build since the `app` layer was written without access to a live compiler.*

---

## Known Limitations

* **Hardware & Build:** Not yet compiled or tested on physical Android devices; layout, gesture feel, animations, and performance remain unverified on hardware.
* **Typography & Icons:** No bundled fonts (headings use platform serif); launcher icon uses a vector drawable rather than a raster set.
* **Reminders:** Exact reminders require the *"Alarms & reminders"* permission on Android 12+; without it, notifications may arrive a few minutes late. Reminders are scheduled two days ahead and refreshed on app launch, every 12 hours via WorkManager, and on system events.
* **Recurrence:** Generated on demand per visible range without end-date or interval (*every N weeks*) support. Series remain anchored to the time zone they were created in.
* **Activity Bounds:** Single activities are limited to 7 days; repeating activities are limited to 24 hours.
* **Calendar Import:** Read-only; timed events appear on the timeline and all-day events appear as chips. Recurring events follow the provider's expansion.
* **Insights Calculation:** Planned time includes imported calendar events; completion counts only your own DAYLINE activities.
* **Focus Timer:** Does not use a foreground-service notification; completion is triggered via an alarm-based notification.
* **Gestures:** Pinch-zoom and drag use custom pointer handling. On-screen buttons (*Earlier / Later / Shorter / Longer*) and TalkBack actions provide full alternatives without gestures.
* **Backups & Localization:** JSON backup files are unencrypted. Database schema is v1 (future updates require Room migrations). English only with inline strings.

---

<div align="center">

**DAYLINE** — *Make Your Day Visible.*

</div>