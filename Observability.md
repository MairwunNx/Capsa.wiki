# Observability

Capsa writes down everything a screen does: each fact, the decision it led to, and each work it started, cancelled, or lost. In a debug build you read it in the log as a journal, and a crash report carries the last events with it. When you need more, an observer of your own gets the same events as calls.

## The journal

Every host writes the journal on its own: `LoggingCapsaObserver` turns the events of the runtime into lines for `CapsaLogger`. Here is the search of the demo, a slow `ap`, a quick `app`, and then `x`, which fails:

```text
Signal Started
Intent QueryChanged(text=ap)
  search: state SearchSlice(query=ap, results=Loading)
  search: start work "search"
Intent QueryChanged(text=app)
  search: state SearchSlice(query=app, results=Loading)
  search: cancel work "search"
  search: start work "search"
Signal ResultsLoaded(items=[Apple, Apricot])
  search: state SearchSlice(query=app, results=Loaded(value=[Apple, Apricot]))
Intent QueryChanged(text=x)
  search: state SearchSlice(query=x, results=Loading)
  search: start work "search"
  search: work "search" failed with java.lang.IllegalStateException: offline
Signal SearchFailed
  search: state SearchSlice(query=x, results=Failed)
```

- **A line without an indent** is a fact: `Intent` from the UI or `Signal` from a work, a neighbour, or the host. `Started` opens every screen.
- **The indented lines** are what the fact caused, as `capability: action`: the new slice, each effect and signal, the start and the cancellation of works.
- **A failed work** gets a line with the error, and its signal from `onError` follows.
- **A dropped answer** reads `search: drop signal ResultsLoaded(…) from cancelled work "search"`: a work answered after the runtime had cancelled it.

The lines follow the order of processing, so you can read a race from the log without a debugger. The lines of one decision go out as one record, so Logcat shows them together.

### Where it goes

`CapsaLogger.Default` writes it to the platform log with the tag `Capsa`, and only while `Capsa.failFast` is on, that is, in a debug build. A release build neither spends time on the journal nor puts the user’s data in the system log. [Errors and crash-free release](Errors-and-crash-free-release#the-logger) names the log of each platform.

The journal reads facts and slices through `toString()`. Keep facts `data class` or `data object`, and the journal stays readable. A debug build fails on a fact without a readable `toString()`, as [Errors and crash-free release](Errors-and-crash-free-release#readable-facts) explains.

### A logger of your own

To keep the journal in a release build, or to send it somewhere else, pass a logger of your own to the host:

```kotlin
import com.mairwunnx.capsa.CapsaLogger

val logger = CapsaLogger { level, error, message ->
    when (level) {
        CapsaLogger.Level.Debug -> if (verboseLogs) println("Capsa: ${message()}")
        CapsaLogger.Level.Error -> crashReporter.record(error, message())
    }
}
```

`CapsaViewModel(logger = logger)` and `rememberCapsa(logger = logger)` take it. `message` is lazy: the journal builds a line only when you call it, so a logger that skips the `Debug` level costs almost nothing.

## The history in a crash report

The runtime keeps the last 32 events apart from the journal, in every build. When a contract breaks, `CapsaViolationException` carries them in its message, so a crash report from a release build shows which facts led to the failure. The history costs a write into an array per event and builds no strings until a violation. [Errors and crash-free release](Errors-and-crash-free-release#the-report) shows such a report line by line.

## An observer of your own

`CapsaObserver` receives the events of the runtime as calls. Every method has an empty default, so you override only what you need:

| Method | When the runtime calls it |
|---|---|
| `onFact(fact)` | A fact starts its way, even one that no capability handles |
| `onDecision(capability, fact, decision)` | A capability returned a decision. A bootstrap comes with `Started` as its fact |
| `onWorkStarted(capability, key)` | A work really started. `WorkPolicy.KeepExisting` may keep the old one and skip the event |
| `onWorkCancelled(capability, key)` | A running work was cancelled |
| `onWorkFailed(capability, key, error)` | A work threw, and `onError` turned the error into a signal |
| `onSignalDropped(capability, key, signal)` | A cancelled work answered, and the runtime threw the answer away |

A host already has an observer: the journal. `CapsaObserver.of` puts yours next to it, so the journal stays. This observer counts the failed works for a dashboard of metrics:

```kotlin
import com.mairwunnx.capsa.CapsaConfig
import com.mairwunnx.capsa.CapsaObserver
import com.mairwunnx.capsa.WorkKey
import com.mairwunnx.capsa.viewmodel.CapsaViewModel
import kotlinx.coroutines.flow.StateFlow

class WorkFailures(private val metrics: Metrics) : CapsaObserver {
    override fun onWorkFailed(capability: String, key: WorkKey, error: Throwable) {
        metrics.count("capsa.$capability.${key.name}.failed")
    }
}

class SearchViewModel(ports: SearchPorts, metrics: Metrics) : CapsaViewModel(config = withWorkFailures(metrics)) {
    val state: StateFlow<SearchSlice> = install(search(ports))
}

private fun withWorkFailures(metrics: Metrics): CapsaConfig {
    val config = CapsaViewModel.defaultConfig()
    return config.copy(observer = CapsaObserver.of(config.observer, WorkFailures(metrics)))
}
```

`defaultConfig()` holds the journal and the work dispatcher of the host, and `copy` changes only the observer. `CapsaObserver.of` passes every event to each observer in the order given. An exception in one of them doesn’t keep the event from the others. With `rememberCapsa`, take `CapsaScope.defaultConfig()` the same way. A host with a logger of its own passes it: `defaultConfig(logger)`.

Keep an observer fast. The runtime calls it on the coroutine that processes facts, so a slow observer holds up the whole screen. `onWorkFailed` is the exception: it runs on the coroutine of the work, so it must be thread-safe. An exception from an observer goes to the error handler of the scope and doesn’t stop the fact.

## In tests

The harness of `capsa-test` is an observer too. It gives a test the handled facts as `harness.facts` and the works as `harness.workEvents`: `Started`, `Cancelled`, `Failed`, and `Dropped`. [Testing](Testing#work-events) shows them at work.

## Read next

[Errors and crash-free release](Errors-and-crash-free-release) shows what Capsa does with a bug and how to send the errors to a crash reporter. [Hosting](Hosting) shows where the logger and the config go.
