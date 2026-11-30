# Getting started

On this page you build the counter of the demo app: a number and three buttons. You write its facts, its slice, its capability, the screen, and a test. It takes about 15 minutes. Add Capsa to your build first, as [Installation](Installation) shows.

<table>
  <tr>
    <th>Android</th>
    <th>iOS</th>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/counter-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/counter-android.webp" width="280" alt="The counter on Android: taps on plus and minus change the number, Reset brings it back to zero"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/counter-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/counter-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/counter-ios.webp" width="280" alt="The counter on iOS: the same screen and the same taps"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/counter-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
  </tr>
</table>

<sub>The same Kotlin code on both platforms. Click a video to watch it in full size.</sub>

## 1. The facts

The user taps three buttons, so the counter owns three intents. An `Intent` is a fact that comes from the UI. The intents of a capability share a sealed interface, so the capability can name them all with one type:

```kotlin
import com.mairwunnx.capsa.Intent

sealed interface CounterIntent : Intent
data object PlusClicked : CounterIntent
data object MinusClicked : CounterIntent
data object ResetClicked : CounterIntent
```

Facts are `data object` or `data class`. The runtime prints them in its journal and in crash reports, so their `toString()` must read well.

## 2. The slice

The slice is the state of one capability. It holds what the data means, a number, and leaves the text to the screen:

```kotlin
data class CounterSlice(val count: Int = 0)
```

## 3. The capability

A capability is a pure function from the slice and a fact to a decision. You build it with `capability` and one reaction per intent:

```kotlin
import com.mairwunnx.capsa.Capability
import com.mairwunnx.capsa.CapabilityScope
import com.mairwunnx.capsa.Decision
import com.mairwunnx.capsa.capability

context(_: CapabilityScope)
fun counter(): Capability<CounterSlice> = capability<CounterSlice, CounterIntent, Nothing>(name = "counter", initial = CounterSlice()) {
    onIntent<PlusClicked> { state, _ -> Decision(state = state.copy(count = state.count + 1)) }
    onIntent<MinusClicked> { state, _ -> Decision(state = state.copy(count = state.count - 1)) }
    onIntent<ResetClicked> { _, _ -> Decision(state = CounterSlice()) }
}
```

- The three type arguments name what the capability owns: its slice, its intents, and its signals. The counter starts no async work, so it has no signals of its own, and `Nothing` says so.
- `onIntent` reacts to one of the capability’s own intents. It returns a `Decision`: here only the new slice, later also works, effects, and signals.
- `context(_: CapabilityScope)` lets only a host and a test create the capability. The UI and the data layer can’t call `counter()`.

## 4. The screen

The screen needs a host: the place where the runtime lives. Capsa has two, and the counter works the same on both.

### Right in the composition

`rememberCapsa` keeps the runtime for this place in the composition, without a view model. Its lambda installs the capability and exposes its slice to the screen:

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedButton
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.mairwunnx.capsa.Intent
import com.mairwunnx.capsa.compose.rememberCapsa

@Composable
fun CounterScreen() {
    val screen = rememberCapsa { expose(install(counter())) }
    val state by screen.state.collectAsStateWithLifecycle()
    CounterContent(state, onIntent = screen::send)
}

@Composable
fun CounterContent(state: CounterSlice, onIntent: (Intent) -> Unit) {
    Column(horizontalAlignment = Alignment.CenterHorizontally, verticalArrangement = Arrangement.spacedBy(16.dp)) {
        Text("${state.count}", style = MaterialTheme.typography.displayLarge)
        Row(horizontalArrangement = Arrangement.spacedBy(16.dp)) {
            Button(onClick = { onIntent(MinusClicked) }) { Text("−1") }
            Button(onClick = { onIntent(PlusClicked) }) { Text("+1") }
        }
        OutlinedButton(onClick = { onIntent(ResetClicked) }) { Text("Reset") }
    }
}
```

`collectAsStateWithLifecycle()` reads the slice while the screen is started, and `send` hands each tap to the runtime.

### In a view model

`CapsaViewModel` is an AndroidX `ViewModel` on Android, iOS, and the desktop. It installs the capability in its constructor, and the screen gets it like any other view model:

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.lifecycle.viewmodel.compose.viewModel
import com.mairwunnx.capsa.viewmodel.CapsaViewModel
import kotlinx.coroutines.flow.StateFlow

class CounterViewModel : CapsaViewModel() {
    val state: StateFlow<CounterSlice> = install(counter())
}

@Composable
fun CounterScreen(viewModel: CounterViewModel = viewModel { CounterViewModel() }) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    CounterContent(state, onIntent = viewModel::send)
}
```

### Which one

| Take | When |
|---|---|
| `rememberCapsa` with a lambda | A small Compose screen: one to three capabilities and little wiring |
| `rememberCapsa` with a `CapsaComposable` class | Compose without view models, or a big screen with many capabilities and effect handlers of its own |
| `CapsaViewModel` | Your project already creates view models, through DI or `viewModel { }`, or the UI isn’t Compose, such as SwiftUI |

The capability doesn’t change between hosts, and neither does its test. [Hosting](Hosting) covers both hosts in depth.

## 5. The test

`capsa-test` tests a capability without UI and without a device:

```kotlin
import com.mairwunnx.capsa.test.capsaHarness
import com.mairwunnx.capsa.test.inCapabilityScope
import com.mairwunnx.capsa.test.replay
import kotlinx.coroutines.test.runTest
import kotlin.test.Test
import kotlin.test.assertEquals

class CounterTest {

    private val counter = inCapabilityScope { counter() }

    @Test
    fun `plus and minus change the count`() {
        val replay = counter.replay(PlusClicked, PlusClicked, MinusClicked)
        assertEquals(CounterSlice(count = 1), replay.state)
    }

    @Test
    fun `reset brings the count back to zero`() {
        val replay = counter.replay(PlusClicked, ResetClicked, from = CounterSlice(count = 5))
        assertEquals(CounterSlice(count = 0), replay.state)
    }

    @Test
    fun `the runtime handles the clicks in order`() = runTest {
        val harness = capsaHarness(counter)

        harness.append(PlusClicked)
        harness.append(PlusClicked)
        harness.append(MinusClicked)
        harness.runCurrent()

        assertEquals(CounterSlice(count = 1), harness.stateOf(counter))
    }
}
```

- `inCapabilityScope` gives the test the scope to create the capability.
- `replay` feeds facts straight into the capability and returns a `Replay` with the slice after them in `state`. It runs no works, so it fits a pure decision like this one.
- `capsaHarness` runs the real runtime on virtual time. `append` only queues a fact, and `runCurrent()` handles what is due.

Run the tests with `./gradlew jvmTest`, or with `./gradlew allTests` on every target.

## What’s next

The counter has no async work, no effects, and one capability. The next pages add them one at a time:

- [Capabilities and slices](Capabilities-and-slices): the bootstrap, signals, and decisions with works.
- [Hosting](Hosting): effects on the screen, saved state, and the lifetime of the runtime.
- [Work and cancellation](Work-and-cancellation): the search screen, where every letter cancels the old request.

The whole counter lives in [`kotlin/samples`](https://github.com/MairwunNx/Capsa/tree/master/kotlin/samples/shared/src/commonMain/kotlin/com/mairwunnx/capsa/samples/counter).
