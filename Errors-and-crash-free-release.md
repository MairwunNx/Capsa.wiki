# Errors and crash-free release

A bug in a capability shouldn’t cost the user the app. Capsa crashes a debug build at once, so you see the bug while you write it, and keeps a release build running on the last good state. In both cases the report tells you which facts led to the failure.

<table>
  <tr>
    <th>Android</th>
    <th>iOS</th>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/crash-free-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/crash-free-android.webp" width="280" alt="The crash-free screen on Android in a release build: taps count up, a tap on “Throw in decide” fails in the capability, the screen keeps the count and shows the error, and the next taps work"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/crash-free-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/crash-free-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/crash-free-ios.webp" width="280" alt="The crash-free screen on iOS: the same bug, and the screen goes on"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/crash-free-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
  </tr>
</table>

<sub>A release build: the bug in <code>decide</code> doesn’t crash the app, and the counter goes on. Click a video to watch it in full size.</sub>

## Debug crashes, release survives

`Capsa.failFast` decides what a bug that Capsa catches does:

- `true`: Capsa crashes the app at once, so the bug can’t hide during development.
- `false`: Capsa hands the error to the logger, and the screen keeps working on its last good state.

Capsa detects the build itself. On Android it reads the `debuggable` flag of the app at startup, on iOS and macOS it checks `Platform.isDebugBinary`, and on the JVM it takes `false`. When detection fails, the value stays `false`, so a release build never crashes because of it. To decide yourself, set it before the first screen, for example in `Application.onCreate`:

```kotlin
Capsa.failFast = BuildConfig.DEBUG
```

A host reads the value once, when it is created.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/crash-free-dark.svg">
  <img alt="The same bug in two builds. Debug, Capsa.failFast = true: the app crashes with CapsaViolationException, and the report lists the history of facts. Release, Capsa.failFast = false: the error goes to CapsaLogger, the slice stays as it was before the fact, and the next facts run as usual" src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/crash-free-light.svg">
</picture>

## What Capsa catches

| Where | What happens in a release build |
|---|---|
| A reaction or a bootstrap throws | A `DecideFailed` violation. The slice stays as it was before the fact, and the next facts run as usual |
| `onError` of a work throws | A `WorkCrashed` violation. The work ends without a signal |
| No capability handles a fact | An `UnhandledFact` violation |
| A chain of signals goes deeper than 8 | A `SignalCycle` violation. The runtime stops the chain |
| A projection throws | The projection skips the value and keeps the last good one |
| A saver throws | The snapshot is skipped, see [Saving state](Saving-state) |
| An effect handler throws, or an effect has no handler | The next effects go on, see [Effects](Effects) |

Each of these goes to the error policy: a crash with `failFast`, a line at the `Error` level of the logger without it.

Capsa doesn’t catch everything:

- **A failing work is no bug.** Its exception goes to `onError`, which turns it into a signal of the capability. That is the normal path, see [Work and cancellation](Work-and-cancellation).
- **Fatal errors pass through.** Out of memory, an internal error of the virtual machine, or a missing class crash every build: the process can’t go on after them.
- **Code outside Capsa.** A composable, a coroutine of your own, or a `viewModelScope` projection is not covered. Build projections on `capsaScope`, see [Projections](Projections).

## The report

A violation reaches the logger, or the crash, as a `CapsaViolationException`. Its message reads well in a crash report without any logs: what broke, where, and the last events of the screen.

```text
DecideFailed: taps failed on Intent BugClicked
Capsa history, newest last:
  Signal Started -> nobody
  Intent TapClicked -> taps
  Intent TapClicked -> taps
  Intent BugClicked -> taps
```

- **The cause.** An exception from a reaction or from `onError` becomes the cause of the violation, so the stack trace leads to the line in the capability.
- **The history.** The last 32 events of the runtime, oldest first: facts and who handled them, the starts and cancels of works, dropped signals, failed works.
- **A frame for grouping.** `UnhandledFact` and `SignalCycle` have no cause. On the JVM and Android, Capsa puts the class of the fact on top of their stack trace, as a method `unhandledFact` or `signalCycle` in the file `Capsa`. A crash reporter then groups the reports by fact, and the R8 mapping file restores its name.
- **R8.** `capsa-core` brings rules that keep the class names of facts and effects in a minified app, so the history stays readable.

`CapsaViolationException` carries the violation and the history as values too: `violation` and `history`.

## Readable facts

The history and the journal print facts with `toString()`. A `data class` or a `data object` prints its name and its values, and R8 keeps that text. A plain `class` prints `a.b@1f2e` in a release report, and nobody can read it.

So every fact and effect is a `data class` or a `data object`. In a debug build the journal of a host checks it: `LoggingCapsaObserver` throws on a fact without a readable `toString()`. The parameter `checkReadableFacts` turns the check on, and by default it follows `Capsa.failFast`. [`capsa-detekt`](Installation#lint-with-detekt) finds such a fact earlier, when detekt runs.

On Kotlin/Native the check can’t read class names, so it looks only at the end of the text: a fact whose `toString()` ends with `@` and its own hash code in hex counts as unreadable. A `data class` always ends with `)` and passes. A fact with a `toString()` of your own that ends that way would fail a debug build by mistake. Keep facts `data`, and the case never comes up.

## The logger

`CapsaLogger` receives the runtime journal at the `Debug` level and the errors at the `Error` level. `CapsaLogger.Default` writes to Logcat on Android, to `NSLog` on iOS and macOS, and to `System.err` on the JVM, with the tag `Capsa`. It writes errors always and the journal only while `failFast` is on, so a release build neither spends time on the journal nor puts the user’s data in the system log.

A release build wants the errors in a crash reporter. Pass a logger of your own to the host:

```kotlin
val logger = CapsaLogger { level, error, message ->
    if (level == CapsaLogger.Level.Error) crashReporter.record(error, message())
}

class ProfileViewModel(ports: ProfilePorts, logger: CapsaLogger) : CapsaViewModel(logger = logger) {
    val state: StateFlow<ProfileSlice> = install(profileForm(ports))
}
```

`rememberCapsa(logger = …)` takes it the same way. The message is lazy: call `message()` only for a line you write, and a skipped journal costs almost nothing. The crash-free screen of the demo uses a logger that shows the last error on the screen, as the video shows.

## Handle an error yourself

The error policy is the last resort. Errors the user should see belong in a slice:

- **A failed request.** `onError` of the work sends a signal, and the reaction shows it: `Load.Failed`, a rollback, an effect with a message. The like of the demo rolls back and shows `ShowLikeError`.
- **A failed effect handler in the host.** Override `onEffectFailed` and turn the failure into a signal, see [Effects](Effects#when-a-handler-in-the-host-fails).
- **A violation in a host of your own.** `CapsaConfig(onViolation = …)` receives every `CapsaViolationException`. By default it throws, and the error policy of the scope decides.

## Read next

[Testing](Testing) fails a test on the first violation with `strict`. [Observability](Observability) writes the journal and follows the runtime with an observer of your own.
