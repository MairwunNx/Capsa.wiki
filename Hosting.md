# Hosting

The host is the entry point of a screen. It installs the capabilities, gives the screen one UI model, sends the user’s intents into the runtime, and performs the effects. It makes no product decisions: those stay in the capabilities.

Capsa has two hosts. `CapsaViewModel` lives in an AndroidX `ViewModel`, and `rememberCapsa` lives right in the Compose composition, with a class or with a lambda. The capabilities, the projections, and the tests stay the same on both.

<table>
  <tr>
    <th>Android</th>
    <th>iOS</th>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/like-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/like-android.webp" width="280" alt="The like screen on Android: a tap turns the heart red at once, and with the server off the like rolls back after the retries"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/like-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/like-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/like-ios.webp" width="280" alt="The like screen on iOS: the same heart, the same retries, and the same rollback"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/like-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
  </tr>
</table>

<sub>The like screen runs on <code>rememberCapsa</code> with a class, without a view model. Click a video to watch it in full size.</sub>

## Which host

| Host | Take it when |
|---|---|
| `CapsaViewModel` | Your project already creates view models, through DI or `viewModel { }`. The screen must keep its works on the back stack, and the navigation keeps no `RetainedValuesStore` per entry. The UI isn’t Compose, such as SwiftUI |
| `rememberCapsa` with a `CapsaComposable` class | Compose without view models, for example on the desktop. A big screen with many capabilities and effect handlers of its own. A screen that moves off `CapsaViewModel`: the body of the class stays the same |
| `rememberCapsa` with a lambda | A small Compose screen: one to three capabilities and little wiring |

One project may use all three. Don’t move a working screen to another host without a reason.

## `CapsaViewModel`

A screen extends `CapsaViewModel` and installs its capabilities in the constructor. The profile form of the demo keeps its input through the death of the process and shows the UI model of a projection:

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.lifecycle.SavedStateHandle
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.lifecycle.createSavedStateHandle
import androidx.lifecycle.viewmodel.compose.viewModel
import com.mairwunnx.capsa.compose.CollectEffects
import com.mairwunnx.capsa.effectHandlers
import com.mairwunnx.capsa.mapState
import com.mairwunnx.capsa.viewmodel.CapsaViewModel
import kotlinx.coroutines.flow.StateFlow

class ProfileViewModel(ports: ProfilePorts, savedStateHandle: SavedStateHandle) : CapsaViewModel(savedStateHandle = savedStateHandle) {
    // The name and the email survive the death of the process: ProfileSaver keeps them in the SavedStateHandle.
    private val form = installSaved(profileForm(ports), ProfileSaver, key = "profile")
    val ui: StateFlow<ProfileUi> = form.mapState(capsaScope) { it.toUi() }
}

@Composable
fun ProfileScreen(onSaved: () -> Unit) {
    val viewModel = viewModel { ProfileViewModel(ProfilePorts(Backend.profile::send), createSavedStateHandle()) }
    val ui by viewModel.ui.collectAsStateWithLifecycle()
    CollectEffects(viewModel.effects, effectHandlers { on<ShowProfileSaved> { onSaved() } })
    ProfileContent(ui, onIntent = viewModel::send)
}
```

`Backend` is the fake server of the demo. A real app builds the ports from its data layer, see [Ports and wiring](Ports-and-wiring).

| Member | What it does |
|---|---|
| `CapsaViewModel(logger, savedStateHandle, config)` | All optional. `savedStateHandle` is needed only for `installSaved` |
| `install(capability)` | Protected: installs a capability and returns its slice as a `StateFlow`. Only while the constructor runs |
| `installSaved(capability, saver, key)` | Protected: the same, and keeps a snapshot of the slice in the `SavedStateHandle`, see [Saving state](Saving-state) |
| `send(intent)` | Hands an intent from the UI to the runtime. Any thread |
| `signal(signal)` | Protected: hands an outside signal to the runtime, such as the result of another screen. See [Communication](Communication) |
| `effects` | The effects the view model didn’t handle itself, for the screen. One consumer |
| `handleEffects()` | Protected: handlers that run in the view model, such as analytics. See [Effects](Effects) |
| `onEffectFailed(effect, error)` | Protected: what happens when such a handler throws |
| `capsaScope` | Protected: the scope for projections, with the error policy of Capsa |

The runtime starts when the constructor ends, or earlier on the first `send` or access to `effects`. So install everything first. Decisions run on the thread of `viewModelScope`, the main thread. Works run on `Dispatchers.Default`.

## `rememberCapsa` with a class

A class extends `CapsaComposable`. Its body looks like a `CapsaViewModel`: the same `install`, `installSaved`, `handleEffects()`, and `capsaScope`. The constructor takes the `CapsaScope` that `rememberCapsa` passes, and whatever the screen needs:

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import com.mairwunnx.capsa.compose.CapsaComposable
import com.mairwunnx.capsa.compose.CapsaScope
import com.mairwunnx.capsa.compose.CollectEffects
import com.mairwunnx.capsa.compose.rememberCapsa
import com.mairwunnx.capsa.effectHandlers
import com.mairwunnx.capsa.mapState
import kotlinx.coroutines.flow.StateFlow

class LikeCapsule(scope: CapsaScope, server: LikeServer) : CapsaComposable(scope) {
    private val like = install(likes(LikePorts(server::setLiked), likes = server.likes))
    val ui: StateFlow<LikeUi> = like.mapState(capsaScope) { it.toUi() }
}

@Composable
fun LikeScreen(onLikeError: () -> Unit) {
    val like = rememberCapsa { LikeCapsule(this, Backend.likes) }
    val ui by like.ui.collectAsStateWithLifecycle()
    CollectEffects(like.effects, effectHandlers { on<ShowLikeError> { onLikeError() } })
    LikeContent(ui, onIntent = like::send)
}
```

The class runs its constructor once, and the runtime starts right after it, on the main thread. Decisions run on `Dispatchers.Main.immediate`, works on `Dispatchers.Default`.

## `rememberCapsa` with a lambda

A small screen needs no class. The lambda gets `CapsaScope` as its receiver, installs the capabilities, and ends with `expose`. The counter does it in one line:

```kotlin
val screen = rememberCapsa { expose(install(counter())) }
val state by screen.state.collectAsStateWithLifecycle()
```

`expose(state)` hands the screen a `CapsaHandle`: the `state` you passed, `send`, `signal`, and `effects`. The state can be a projection, a `data class` of several flows, or `Unit`. The like screen without a class looks like this:

```kotlin
@Composable
fun LikeScreen(server: LikeServer, onLikeError: () -> Unit) {
    val like = rememberCapsa {
        val like = install(likes(LikePorts(server::setLiked), likes = server.likes))
        expose(like.mapState(capsaScope) { it.toUi() })
    }
    val ui by like.state.collectAsStateWithLifecycle()
    CollectEffects(like.effects, effectHandlers { on<ShowLikeError> { onLikeError() } })
    LikeContent(ui, onIntent = like::send)
}
```

The receiver offers `install`, `installSaved`, `handleEffects { }`, `onEffectFailed { }`, `capsaScope`, and `expose`. The two ways don’t mix: a lambda that installs and also returns a `CapsaComposable`, or returns anything but a class or a handle, throws at once.

## How long the runtime lives

`rememberCapsa` creates the runtime once for its place in the composition, and the rest follows on its own:

- **Keys.** What the lambda reads is fixed when it runs, as with `viewModel { }`. Pass the values that should create a new runtime as `keys`: `rememberCapsa(id) { … }`. A new key stops the old runtime and its works.
- **Rotation.** `retain` keeps the runtime through a configuration change on Android, and the works keep running. iOS, macOS, and the desktop don’t recreate the composition.
- **The death of the process.** `installSaved` writes its snapshots into the saveable state registry, the store of `rememberSaveable`. The slices come back when the screen is created again. Without a registry the capability works and nothing is saved.
- **The end of the screen.** When the screen leaves the composition for good, the runtime and its works stop.
- **The `Application`, never the activity.** The runtime outlives the activity on Android. Pass `LocalContext.current.applicationContext as Application` to the class, never the activity or its `Context`, or the old activity leaks after a rotation.

A `CapsaViewModel` lives as long as its `ViewModelStore`, the same as any view model.

### The back stack

A screen on the back stack leaves the composition. Without a store of its own it loses its runtime: the works stop, and only the slices of `installSaved` come back on return. A navigation that gives each entry its own `RetainedValuesStore` keeps the runtime while the entry stays on the back stack. The demo does it for Navigation 3 with a decorator:

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import androidx.compose.runtime.retain.retainRetainedValuesStoreRegistry
import androidx.navigation3.runtime.NavEntryDecorator

@Composable
fun <T : Any> rememberRetainedValuesStoreNavEntryDecorator(): NavEntryDecorator<T> {
    val registry = retainRetainedValuesStoreRegistry()
    return remember(registry) {
        NavEntryDecorator(onPop = registry::clearChild) { entry ->
            registry.LocalRetainedValuesStoreProvider(entry.contentKey) { entry.Content() }
        }
    }
}
```

`NavDisplay` takes it next to the decorators for saved state and view models:

```kotlin
NavDisplay(
    backStack = backStack,
    onBack = back,
    entryDecorators = listOf(
        rememberSaveableStateHolderNavEntryDecorator(),
        // Each entry gets its own ViewModelStore, so a CapsaViewModel lives while its screen is on the back stack.
        rememberViewModelStoreNavEntryDecorator(),
        // And its own RetainedValuesStore, so does a runtime from rememberCapsa.
        rememberRetainedValuesStoreNavEntryDecorator(),
    ),
    entryProvider = entryProvider { /* the screens */ },
)
```

## Effects on the screen

`CollectEffects` handles the effects of a host while the screen is at least `STARTED`:

```kotlin
CollectEffects(like.effects, effectHandlers { on<ShowLikeError> { onLikeError() } })
```

- Below `STARTED` it stops collecting, and the effects wait in the buffer. So a navigation effect from the background runs when the screen comes back.
- `effects` has one consumer. Collect it once per screen: two collectors split the effects between them.
- An effect without a handler, or a handler that throws, goes to the error policy: a debug build crashes, a release build logs it.
- A handler is synchronous. For async work, launch a coroutine in it, or better, describe the work in the capability.

[Effects](Effects) covers the handlers in the host and the failures.

## When the screen is visible

Nobody reports visibility by hand. The runtime counts the screen as visible while someone collects a slice, a projection, or `effects`, and the app is in the foreground. `collectAsStateWithLifecycle()` and `CollectEffects` stop below `STARTED`, so the back stack and the background hide the screen, and streams with `whileVisible` pause. [Streams](Streams#when-the-screen-is-visible) explains the details and the traps.

## Slot

`Slot<U>` is a typed boundary of the UI: it draws one UI model and sends intents, and its type gives it no way to reach a router, a view model, or a second slice.

```kotlin
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import com.mairwunnx.capsa.compose.Slot

val likeSlot = Slot<LikeUi> { ui, onIntent, modifier ->
    TextButton(onClick = { onIntent(LikeClicked) }, modifier = modifier) { Text(ui.label) }
}
```

A screen calls it as `likeSlot(ui, onIntent = like::send)`. Use a slot only at a real boundary: a shared host, several UI implementations, or a public module. Inside one screen, a plain composable does the job.

## SwiftUI

A SwiftUI screen takes `CapsaViewModel` from `capsa-viewmodel` through the framework of your shared module. The Swift side does three things:

- It keeps the view model as long as the view lives and calls `send` on the user’s actions.
- It collects the UI model and `effects.flow` only while the view is on screen, for example in `.task { }`. That collection is what makes the screen visible.
- It calls `effects.fail(error)` when its effect handler fails, so the error policy of Capsa sees it.

The capabilities and their tests stay in Kotlin, shared with Android.

## Read next

[Getting started](Getting-started) builds a screen on both hosts. [Effects](Effects), [Saving state](Saving-state), and [Testing](Testing) go deeper into what a host does.
