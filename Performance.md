# Performance

A screen on Capsa spends a few microseconds on each tap, even on a phone from 2018. The runtime never cost a single frame in the demo app, and the libraries bring a baseline profile, so your app runs their hot paths compiled from the first launch.

This page shows what Capsa costs and how I measured it. To run the benchmarks yourself, see [Releasing](Releasing#benchmarks).

## What a fact costs

The table shows the time of one operation: from `send` to the new slice, a lookup of a reaction, a keystroke in a search. The phone is a Pixel 3 XL from 2018. The laptop is an Apple M4 Max, with the JVM on JDK 17 and Kotlin/Native on `macosArm64`.

| Operation | Pixel 3 XL, ART | JVM | Kotlin/Native |
|---|---:|---:|---:|
| A fact through the runtime, 1 or 10 capabilities | 2.2 µs | 70 ns | 360 ns |
| `decide` of a capability, 1 to 30 reactions | 164 ns | 2.5 ns | 30 ns |
| An effect through its handler, 1 to 30 handlers | 82 ns | 2.2 ns | 25 ns |
| `combineState` of three slices, one slice changes | 7.2 µs | 206 ns | 730 ns |
| A keystroke with `WorkPolicy.Latest` and a debounce | 78 µs | 2.3 µs | 189 µs |
| A `stream` of 10 000 signals | 18.6 ms | 0.53 ms | 2.6 ms |
| A violation report with the full history | 171 µs | 5.4 µs | 6.2 µs |

A frame at 60 Hz lasts 16.7 ms. So on the phone a tap through the runtime takes about 0.01 % of a frame, and even a debounced keystroke, the most expensive everyday operation, stays under half a percent.

### It doesn’t grow with the screen

The time of a fact stays the same with one capability or ten, and `decide` stays the same with one reaction or thirty. The runtime remembers which capabilities take each class of fact, and each capability remembers its reaction for each class. A big screen pays a lookup in a map, not a walk over every capability and every reaction.

### Where the time goes

- **A keystroke with a debounce** cancels the waiting request and starts a new one: a fact, a cancellation, and a new coroutine with a timer. That is the price of “search as you type” without races, and Capsa pays it once per keystroke.
- **A stream** costs about 1.9 µs per signal on the phone: each value becomes a fact and goes through `decide`. A stream that ticks once a second or pages a list never shows up. A sensor at hundreds of values a second deserves a `sample` or `conflate` on the flow before the work.
- **A violation report** renders the last 32 events and builds an exception with a stack trace. It happens only when a screen has a bug, and the debug build crashes on it anyway.

On Kotlin/Native a debounced keystroke costs more than on the phone: the timer of `delay` and its cancellation are slow there. It still stays under 0.2 ms, about 1 % of a frame.

## Frames on a real phone

The demo app ran on the Pixel 3 XL as a release build with its baseline profile, 20 times per scenario:

| Scenario | Frames | CPU time of a frame, P50 / P90 / P99 | Slowest frame against the deadline |
|---|---:|---|---:|
| Search: fast typing, each character a new query | 62 | 3.3 / 5.3 / 6.8 ms | 9.9 ms early |
| Clock: a stream ticks for five seconds | 4 | 9.0 / 12.0 / 12.4 ms | 2.7 ms early |
| Dashboard: two capabilities refresh three times | 8 | 3.5 / 6.5 / 7.2 ms | 12.0 ms early |

No frame came late, not even the slowest one in a hundred. Fast typing cancels a request on every character, and the screen still draws each frame in about a third of its time. A cold start of the demo takes 420 ms to the first frame, and Capsa barely shows in it.

## What you get without doing anything

- **A baseline profile in the AAR.** `capsa-core`, `capsa-host`, `capsa-viewmodel`, and `capsa-compose` carry `baseline-prof.txt` with the hot paths of the runtime. The Android build of your app merges it, and ART compiles that code at install time instead of interpreting it on the first screens.
- **A quiet release build.** `CapsaLogger.Default` writes the journal only while `Capsa.failFast` is on. A release build doesn’t format a line for each fact, as [Observability](Observability#where-it-goes) explains.
- **Work only for a visible screen.** Works with `whileVisible` pause while the screen is hidden or the app is in the background, so a stream doesn’t burn the battery behind another screen. [Streams](Streams) shows how.

## How I measured

- **The JVM and Kotlin/Native.** `kotlin/capsa-benchmarks` runs the operations of [What a fact costs](#what-a-fact-costs) with kotlinx-benchmark: JMH on the JVM, its native runner on `macosArm64`. Every release compares the JVM numbers with a baseline and stops when one got more than 25 % slower.
- **Android.** `kotlin/capsa-benchmarks-android` runs the same benchmark classes in ART with androidx.benchmark, on a release build compiled ahead of time. `kotlin/samples/macrobenchmark` measures the frames and the start of the demo app. `tools/device_bench.sh` runs both on a phone over USB and writes the results to [`results/pixel-3-xl.json`](https://github.com/MairwunNx/Capsa/blob/master/kotlin/capsa-benchmarks-android/results/pixel-3-xl.json).
- **The tests on a phone.** `installSaved` goes through a real `Bundle` and a `Parcel`, and a `Slot` draws and takes taps in a real window.

The numbers tell the order of magnitude, not a contest: the operations run on `Dispatchers.Unconfined`, without the hop to the main thread that a real app makes. They don’t compare Capsa with other libraries.

## Read next

[Work and cancellation](Work-and-cancellation) explains what a work costs and when the runtime cancels it. [Debounce and retries](Debounce-and-retries) shows the search that the keystroke benchmark measures.
