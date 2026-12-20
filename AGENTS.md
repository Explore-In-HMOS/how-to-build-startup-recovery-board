# How to Build Startup Recovery Board

HarmonyOS smart watch codelab for the App Startup framework. Four startup tasks declared in `startup_config.json` run before the UI: TaskA (config, 1500 ms) → TaskB (data, 1200 ms) → TaskC (analytics, 800 ms) as a dependency chain, and TaskD (network check, 2000 ms) on its own. Each task writes its start and end time to `AppStorage`. The main page replays that timeline on a `Canvas` ring, lighting one 80° arc per task at its real relative offset; when all four are done, "View results" opens a summary with each task's `getStartupTaskResult()` string, duration bar and the total wall-clock time. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder (`summary`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | Ability Kit (`StartupTask`, `StartupConfigEntry`, `StartupListener`, `startupManager`), ArkUI (`Canvas`), Performance Analysis Kit (`hilog`), Basic Services Kit (`BusinessError`) |
| Permissions | None |
| Startup | `module.json5` `appStartup: $profile:startup_config`; all tasks `runOnThread: mainThread`, `waitOnMainThread: false`; config timeout 30,000 ms |
| Bundle | `com.hmosdemos.wearable.how_to_build_startup_recovery_board_on_watch` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/resources/base/profile/startup_config.json` | Task list (`TaskA`–`TaskD`, `srcEntry`) and `configEntry` |
| `entry/src/main/ets/startup/MyStartupConfig.ets` | `onConfig()`: timeout and `StartupListener.onCompleted`, which sets `allTasksCompleted`, `allTasksCompletedTime` and on error `startupError` in `AppStorage` |
| `entry/src/main/ets/startup/TaskA.ets` … `TaskD.ets` | `@Sendable` `StartupTask` subclasses: simulated delay, `task<X>_start`/`task<X>_end` in `AppStorage`, result string, `dependencies` getter |
| `entry/src/main/ets/pages/Index.ets` | `ARCS` definitions, ring drawing on `CanvasRenderingContext2D`, `beginReplay` (retries every 400 ms until timings exist), `scheduleTaskCompletion`; `SummaryView` with `loadResults` and `TaskCard` |
| `entry/src/main/resources/base/element/color.json` | `task_a`…`task_d` colors matching the hex strings in `ARCS` |

## Gotchas

- `SummaryView.loadResults` reads `AppStorage` keys `${taskName}_start` with `taskName` = `TaskA`, so `TaskA_start`; the tasks write `taskA_start`. Durations and total time show 0 until the key case matches.
- Canvas `strokeStyle` needs hex strings; keep `ARCS` colors in step with `color.json` by hand.
- The replay only visualizes the recorded timeline after the fact; the ring does not observe the tasks live. Nothing in the code performs a "recovery" despite the repo name.
- Dependencies are declared twice: in each task's `dependencies` getter and in the summary's `meta` table.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator; cold start the app to rerun the startup tasks. Filter `hilog` by `TaskA`…`TaskD`, `StartupConfig`, `IndexPage`, `SummaryPage`. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- A new startup task needs an entry in `startup_config.json`, a class under `startup/`, an arc in `ARCS` and a row in the summary `meta`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
