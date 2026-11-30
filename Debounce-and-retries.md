# Debounce and retries

Two parameters of a work change when its request leaves. `debounce` waits for a pause in the user’s input, so fast typing sends one request instead of ten. `retry` repeats a failed request with a growing pause, so a glitch shorter than the retries never reaches the user. Both are data in the work: the runtime does the waiting, and the capability stays a pure function.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/debounce-retry-dark.svg">
  <img alt="Debounce: three keystrokes, “c”, “ca”, and “cat”, each cancel the wait and start it again, and one request leaves after 300 ms of quiet. Retry: the first attempt fails, the pause grows from 1 s to 2 s, and the third attempt answers with Sent" src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/debounce-retry-light.svg">
</picture>

## Debounce

The search of the demo waits 300 ms after the last character:

```kotlin
val works = object {
    // WorkPolicy.Latest by default: each new character cancels the pause or the request of the previous one.
    fun search(query: String) = work(key = SEARCH, onError = { SearchFailed }, debounce = 300.milliseconds) { ResultsLoaded(ports.search(query)) }
}
```

The work waits for `debounce` and only then calls its block. Together with `WorkPolicy.Latest`, the default, that is a debounce: every character starts the work again, and the new start cancels the wait of the old one. The request leaves once, 300 ms after the user stopped typing.

- The wait is part of the work, so a `cancel` by the key cancels the wait too. A blank query in the search sends nothing.
- With `KeepExisting` the first start wins, and the runtime ignores the later characters. A debounce needs `Latest`.
- `stream` has no `debounce`. Debounce the flow inside its block, for example with `debounce` from kotlinx.coroutines.
- A `delay` at the start of the block works too, but it hides the pause from a reader. The parameter shows up in the signature and in the `toString()` of the work: `Work(search, Latest, debounce=300ms)`.

### Loading after the pause

The search of the demo shows its loader with the first character. A screen that keeps the old results while the user types takes two works: one that only waits and one that loads.

```kotlin
data class QueryPaused(val query: String) : SearchSignal

private val PAUSE = WorkKey("pause")

val works = object {
    fun pause(query: String) = work(key = PAUSE, onError = { SearchFailed }, debounce = 300.milliseconds) { QueryPaused(query) }
    fun search(query: String) = work(key = SEARCH, onError = { SearchFailed }) { ResultsLoaded(ports.search(query)) }
}

onIntent<QueryChanged> { state, changed ->
    if (changed.text.isBlank()) {
        Decision(state = state.copy(query = changed.text, results = Load.Loaded(emptyList())), cancels = listOf(PAUSE, SEARCH))
    } else {
        Decision(state = state.copy(query = changed.text), work = works.pause(changed.text))
    }
}
onSignal<QueryPaused> { state, paused -> Decision(state = state.copy(results = Load.Loading), work = works.search(paused.query)) }
```

The reactions to `ResultsLoaded` and `SearchFailed` stay as in the search on [Work and cancellation](Work-and-cancellation#a-work). Every character restarts `PAUSE`, so `QueryPaused` comes only for the text the user stopped at. A request that already runs keeps going while the user types. The next `QueryPaused` restarts `SEARCH`, and the runtime drops the old answer.

## Retries

The like of the demo tries three more times before it rolls back:

```kotlin
// Three more tries, after 0.5, 1, and 2 seconds. Only then the like rolls back.
private val retry = Retry(times = 3, delay = 500.milliseconds, factor = 2.0)

val works = object {
    fun save(liked: Boolean) = work(key = SAVE, onError = { LikeFailed }, retry = retry) { LikeSaved(ports.setLiked(liked)) }
}
```

`Retry` takes five parameters:

| Parameter | What it sets |
|---|---|
| `times` | How many times to retry after the first failure. At least 1 |
| `delay` | The pause before the first retry |
| `factor` | The multiplier of the pause, at least `1.0`. The pause before retry `n`, counted from zero, is `delay * factor^n`. `1.0` keeps it constant, `2.0` doubles it |
| `maxDelay` | The upper bound of the pause, not negative. No bound by default |
| `retryIf` | Which errors to retry. All of them by default |

- `onError` gets the error only after the last retry fails. Until then the slice doesn’t change, and the reactions see nothing.
- The debounce waits once, before the first attempt. The retries don’t wait for it again.
- A cancel or a new start under `Latest` stops the retries too.
- A wrong value, such as `times = 0`, `factor = 0.5`, or a negative `maxDelay`, throws `IllegalArgumentException` when the `Retry` is created.

Retry only what may pass on its own. A wrong password fails the same way every time, and three retries only make the user wait:

```kotlin
private val retry = Retry(times = 3, delay = 1.seconds, factor = 2.0, maxDelay = 5.seconds, retryIf = { it is NetworkException })
```

### Retries in a stream

In a `stream`, `retry` subscribes again after a failure. The counter of attempts covers the whole life of the stream: a subscription that delivered values for an hour and then failed has as many retries left as it hasn’t used yet. When the last one fails, `onError` sends its signal, and the stream ends.

## Testing the waits

The test harness runs on virtual time, so a test moves the clock instead of waiting. The like of the demo checks every retry:

```kotlin
@Test
fun `a failing save retries with backoff and then rolls back`() = runTest {
    var calls = 0
    val likes = inCapabilityScope {
        likes(LikePorts { calls++; throw NetworkException() }, likes = 128)
    }
    val harness = capsaHarness(likes)

    harness.append(LikeClicked)
    harness.runCurrent()
    assertEquals(1, calls)

    harness.advanceTimeBy(500.milliseconds)
    assertEquals(2, calls)
    harness.advanceTimeBy(1.seconds)
    assertEquals(3, calls)
    harness.advanceTimeBy(2.seconds)
    assertEquals(4, calls)

    assertEquals(LikeSlice(liked = false, likes = 128), harness.stateOf(likes))
    assertEquals(listOf(ShowLikeError), harness.effects)
}
```

Use `advanceTimeBy` here, never `advanceUntilIdle`: the runtime lives in the background scope of the test, and `advanceUntilIdle` doesn’t wait for it. [Testing](Testing) explains why.

## Read next

[Work and cancellation](Work-and-cancellation) has the keys and the policies that a debounce relies on. [Effects](Effects) shows the error that the like sends after the last retry.
