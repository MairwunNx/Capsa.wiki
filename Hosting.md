# Hosting

The host is the entry point of a screen: it installs the capabilities, starts the runtime, hands the UI one model, passes the user’s intents to the runtime, and hands the effects to their handlers. A whole host can fit on one line:

```kotlin
val screen = rememberCapsa { expose(install(counter())) }
val state by screen.state.collectAsStateWithLifecycle()
```

The host makes no product decisions: those stay in the capabilities. The capabilities, the projections, and the tests stay the same on every host.

## Which host

| Host | Take it when |
|---|---|
| `rememberCapsa` with a lambda | A small Compose screen: one to three capabilities and little wiring |
| `rememberCapsa` with a `CapsaComposable` class | Compose without view models, such as on the desktop, or a big screen with effect handlers of its own |
| `CapsaViewModel` | Your project already creates view models, the UI isn’t Compose (SwiftUI), or the runtime must keep its works while the screen is on the back stack, and the navigation has no `RetainedValuesStore` per entry |

One project may use all three. Don’t move a working screen to another host without a reason.

## `rememberCapsa` with a lambda

The lambda gets `CapsaScope` as its receiver, installs the capabilities, and ends with `expose`. `expose(state)` hands the screen a `CapsaHandle`: the `state` you passed, `send`, `signal`, and `effects`. The state can be a slice, a projection, a `data class` of several flows, or `Unit`:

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

The receiver also offers `installSaved`, `handleEffects { }`, `onEffectFailed { }`, and `capsaScope`. The lambda returns either a handle or a `CapsaComposable`: anything else, or a lambda that installs and also returns a class, throws at once.

## `rememberCapsa` with a class

A bigger screen moves its body into a class that extends `CapsaComposable`. It takes the `CapsaScope` that `rememberCapsa` passes, and whatever the screen needs:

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

The body has the same `install`, `installSaved`, `handleEffects()`, and `capsaScope` as a `CapsaViewModel`, so a screen moves between the two without changes. The constructor runs once, and the runtime starts right after it, on the main thread. Decisions run on `Dispatchers.Main.immediate`, works on `Dispatchers.Default`.

## `CapsaViewModel`

A view model extends `CapsaViewModel` and installs its capabilities in the constructor. The profile form of the demo keeps its input through the death of the process:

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

The runtime starts when the constructor ends, or earlier on the first `send` or access to `effects`, so install everything first. Decisions run on the thread of `viewModelScope`, the main thread. Works run on `Dispatchers.Default`.

## How long the runtime lives

A `CapsaViewModel` lives as long as its `ViewModelStore`, like any view model. `rememberCapsa` creates the runtime once for its place in the composition:

- **Keys.** What the lambda reads is fixed when it runs, as with `viewModel { }`. Pass the values that should create a new runtime as `keys`: `rememberCapsa(id) { … }`. A new key stops the old runtime and its works.
- **Rotation.** `retain` keeps the runtime and its works through a configuration change on Android. iOS, macOS, and the desktop don’t recreate the composition.
- **The death of the process.** `installSaved` writes its snapshots into the saveable state registry, see [Saving state](Saving-state).
- **The end of the screen.** When the screen leaves the composition and no `RetainedValuesStore` keeps the runtime, the runtime and its works stop.
- **The `Application`, never the activity.** On Android the runtime outlives the activity through a rotation. Pass `LocalContext.current.applicationContext as Application` to the class, never the activity or its `Context`, or the old activity leaks after a rotation.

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

## Effects and visibility

`CollectEffects` handles the effects of a host while the screen is at least `STARTED`:

```kotlin
CollectEffects(like.effects, effectHandlers { on<ShowLikeError> { onLikeError() } })
```

Collect `effects` once per screen: it has one consumer. [Effects](Effects#on-the-screen) covers the buffer, the handlers in the host, and the failures.

Nobody reports visibility by hand. The screen counts as visible while someone collects a slice, a projection, or `effects` and the app is in the foreground, so streams with `whileVisible` pause on the back stack and in the background. [Streams](Streams#when-the-screen-is-visible) explains the details and the traps.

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

A screen calls it as `likeSlot(ui, onIntent = like::send)`. Use a slot only at a real boundary: a shared host, several UI implementations, or a public module. Inside one screen, a plain composable is enough.

## SwiftUI

A SwiftUI screen takes `CapsaViewModel` from `capsa-viewmodel` through the framework of your shared module. The Swift side does three things:

- It keeps the view model as long as the view lives and calls `send` on the user’s actions.
- It collects the UI model and `effects.flow` only while the view is on screen, for example in `.task { }`. That collection is what makes the screen visible.
- It calls `effects.fail(error)` when its effect handler fails, so the error policy of Capsa sees it.

The capabilities and their tests stay in Kotlin, shared with Android.

## Read next

[Getting started](Getting-started) builds a screen on both hosts. [Effects](Effects), [Saving state](Saving-state), and [Testing](Testing) go deeper into what a host does.
