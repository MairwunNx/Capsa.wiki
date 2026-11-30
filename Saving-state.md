# Saving state

A phone ends an app in the background when it needs memory. When the user comes back, the app starts again, and every slice starts from its initial value. `installSaved` keeps the part of a slice that the user typed or chose, so the screen comes back the way the user left it.

<table>
  <tr>
    <th>Android</th>
    <th>iOS</th>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/profile-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/profile-android.webp" width="280" alt="The profile form on Android: the user types a name and an email, the app goes to the background, and the form comes back with the input"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/profile-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/profile-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/profile-ios.webp" width="280" alt="The profile form on iOS: the same input comes back"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/profile-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
  </tr>
</table>

<sub>On Android the system ends the app during the pause, so the video shows only the launcher there. The input still comes back. Click a video to watch it in full size.</sub>

## A saved slice

The profile form of the demo keeps the name and the email. Two pieces do it: a saver that turns the slice into a snapshot and back, and `installSaved` in the host.

```kotlin
import com.mairwunnx.capsa.SliceSaver
import kotlinx.serialization.KSerializer
import kotlinx.serialization.Serializable

/** What the form keeps through the death of the process: the input, not the request or its error. */
@Serializable
data class ProfileSnapshot(val name: String, val email: String)

object ProfileSaver : SliceSaver<ProfileSlice, ProfileSnapshot> {
    override val serializer: KSerializer<ProfileSnapshot> = ProfileSnapshot.serializer()

    override fun save(state: ProfileSlice) = ProfileSnapshot(state.name, state.email)

    override fun restore(saved: ProfileSnapshot) = ProfileSlice(name = saved.name, email = saved.email)
}
```

```kotlin
class ProfileViewModel(ports: ProfilePorts, savedStateHandle: SavedStateHandle) : CapsaViewModel(savedStateHandle = savedStateHandle) {
    // The name and the email survive the death of the process: ProfileSaver keeps them in the SavedStateHandle.
    private val form = installSaved(profileForm(ports), ProfileSaver, key = "profile")
    val ui: StateFlow<ProfileUi> = form.mapState(capsaScope) { it.toUi() }
}

@Composable
fun ProfileScreen() {
    val viewModel = viewModel { ProfileViewModel(ProfilePorts(Backend.profile::send), createSavedStateHandle()) }
    // …
}
```

The snapshot is a `@Serializable` class, so the module needs the kotlinx.serialization plugin, see [Installation](Installation). `SliceSaver<S, P>` has three members:

| Member | What it does |
|---|---|
| `serializer` | Writes the snapshot into the saved state and reads it back, on every platform |
| `save(state)` | Makes a snapshot of the slice, or returns `null` to save nothing |
| `restore(saved)` | Builds the initial slice from a snapshot |

## What to keep

Keep what the user did on the screen: the text in the fields, a chosen tab, a picked filter. Leave out the rest:

- **Data from the network.** It’s cheaper and fresher to load again. The bootstrap does that, see [How it works](#how-it-works).
- **Requests in flight.** The form keeps neither `sending` nor `error`. A work doesn’t survive the death of the process, so a restored `sending = true` would show a spinner forever.
- **Anything big.** Saved state on Android goes through a small buffer, and too much of it crashes the app with `TransactionTooLargeException`. Keep ids, not lists.

## How it works

- **When it saves.** `save` runs only when the platform saves the screen, not on every change of the slice. A typing user costs nothing.
- **When it restores.** `installSaved` reads the snapshot before it installs the capability. The capability then starts from the restored slice instead of its `initial`.
- **The bootstrap gets the restored slice.** Works don’t survive the death of the process, so the bootstrap starts them again. Skip what the slice already holds: `work = works.load().takeIf { state.items == Load.Loading }`.
- **Keys.** `key` names the snapshot. Keep it unique within the screen.
- **A broken snapshot.** A snapshot that fails to decode goes to the error policy, and the capability starts from `initial`. A `save` that throws goes to the error policy too and saves nothing under its key. The other keys of the screen save as usual.

## On each host

| Host | Where the snapshot goes |
|---|---|
| `CapsaViewModel` | The `SavedStateHandle` of the view model. Pass it to the constructor, as the profile form does with `createSavedStateHandle()`. Without it `installSaved` throws `IllegalStateException` |
| `rememberCapsa` | The saveable state registry of the composition, the same one that `rememberSaveable` uses. Without a registry the capability works and nothing is saved |

The same `installSaved(capability, saver, key)` works in a `CapsaComposable` class and in the lambda of `rememberCapsa`.

## On each platform

- **Android** saves the state when the app goes to the background and hands it back after the system ends the process. The Android video at the top of the page shows it: during the pause the system ends the app, and the form comes back with its input.
- **iOS.** Compose Multiplatform keeps saved state only in memory, so an app that iOS ends in the background would start empty. The demo stores the root saveable state registry in `@SceneStorage` itself: see `SceneState.kt` and `ContentView.swift` in [the samples](https://github.com/MairwunNx/Capsa/tree/master/kotlin/samples). iOS drops the stored state when the user closes the app in the switcher.
- **The desktop** has no saved state. The input lives while the window is open.

## Testing a saver

A saver is two plain functions, so a test checks the round trip without a runtime:

```kotlin
@Test
fun `the form keeps its input and drops its error`() {
    val typed = ProfileSlice(name = "Alex", email = "alex@example.com", sending = true, error = ProfileError.SendFailed)

    val restored = ProfileSaver.restore(ProfileSaver.save(typed))

    assertEquals(ProfileSlice(name = "Alex", email = "alex@example.com"), restored)
}
```

## Read next

[Hosting](Hosting) explains how long each host keeps its runtime. [Errors and crash-free release](Errors-and-crash-free-release) shows where a broken snapshot goes.
