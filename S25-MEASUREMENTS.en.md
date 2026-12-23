# Maria 6.89 on Samsung Galaxy S25

[Українська](S25-MEASUREMENTS.md) · [6.95 verification](VERIFICATION.en.md) · [Downloads](README.en.md)

**6 December 2026 · Historical results for 6.88 and 6.89.** The phone was charging during all three runs. These short measurements of Maria’s main process cannot establish daily battery use. There are no equivalent measurements for 6.95.

## Results

| Build | Scenario | Time, s | CPU, % of one core | Frames | Delayed frames | PSS memory, MiB |
|---|---|---:|---:|---:|---:|---:|
| 6.88 | Idle in foreground | 32.15 | 2.27 | 336 | 9 | 97.9 |
| 6.88 | Battery question and spoken reply | 15.2 | 6.97 | 384 | 3 | 116.7 |
| 6.88 | In background | 18.18 | 0.0 | 0 | 0 | 58.2 |
| 6.89, first run | Idle in foreground | 32.27 | 0.74 | 118 | 5 | 76.9 |
| 6.89, first run | Battery question and spoken reply | 15.15 | 5.15 | 358 | 5 | 120.1 |
| 6.89, first run | In background | 18.15 | 0.0 | 0 | 0 | 55.7 |
| 6.89, final build | Idle in foreground | 32.16 | 0.84 | 130 | 4 | 76.4 |
| 6.89, final build | Battery question and spoken reply | 15.22 | 6.44 | 375 | 3 | 120.4 |
| 6.89, final build | In background | 18.22 | 0.0 | 0 | 0 | 54.2 |

Version 6.89 increased the pause between idle movements. Listening and speaking use no such delay. Frame counts include periods when the screen was still, so they cannot establish the frame rate of active animation.

## Method

1. Maria stayed in the foreground without input.
2. The tester typed “Сколько заряда батареи осталось на телефоне” (How much battery is left?) and checked the log for an Android query and the start of speech synthesis. The microphone was not tested.
3. Background measurement began four seconds after returning to the Android home screen.

CPU usage was calculated from the change in process CPU time over each interval. Frame statistics came from `gfxinfo`. PSS records the process’s proportional share of memory at the end of each interval. Peak memory was not measured. Phone temperature, other apps and synthesis duration can affect individual results.

## Additional checks

The S25 passed 27 tests covering avatar transitions, task cancellation, gallery tile reuse and location permission denial, among other scenarios. The test simulated permission denial and left the owner’s permissions unchanged.

Android confirmed the conditions for background photo indexing. The phone must be charging and idle with sufficient battery charge. User-initiated searches also work while unplugged.

The 6.89 copy matched the SHA-256 digest of the installed APK

`3118eec9fe37aff949f432b743d81f2e7743338af0fe83de4d1266832b102359`
