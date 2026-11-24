# Communication

Capabilities never call each other and never read each other’s slices. Inside a screen they talk through signals, and the runtime delivers each signal to every capability that handles it. Screens don’t share a runtime at all: they share a source in the app and see it through their ports.

<table>
  <tr>
    <th>Android</th>
    <th>iOS</th>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/two-screens-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/two-screens-android.webp" width="280" alt="Two screens on Android: the user opens a note, stars it, goes back, and the list already shows the star"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/two-screens-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/two-screens-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/two-screens-ios.webp" width="280" alt="Two screens on iOS: the same star appears in the list"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/two-screens-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
  </tr>
</table>

<sub>The details and the list never talk: they share the store of notes. Click a video to watch it in full size.</sub>

## Inside a screen

The owner of a scenario tells its neighbours what it decided with a signal of its own. A neighbour listens with `onSignal` and imports the signal from the owner’s file, so the link between them shows up in the imports.

The dashboard of the demo has a refresh button that belongs to neither tile. An intent has one owner on a screen, so a small capability with a `Unit` slice owns the button and turns the click into a signal:

```kotlin
sealed interface DashboardIntent : Intent
data object RefreshClicked : DashboardIntent

sealed interface DashboardSignal : Signal

/** Tells every tile of the dashboard to load again. */
data object RefreshRequested : DashboardSignal

context(_: CapabilityScope)
fun dashboardRefresh(): Capability<Unit> = capability<Unit, DashboardIntent, DashboardSignal>(name = "refresh", initial = Unit) {
    onIntent<RefreshClicked> { state, _ -> Decision(state = state, signal = RefreshRequested) }
}
```

Both tiles react to `RefreshRequested`, and neither knows about the other:

```kotlin
// In the weather tile.
onSignal<RefreshRequested> { _, _ -> Decision(state = WeatherSlice(), work = works.load()) }

// In the tasks tile.
onSignal<RefreshRequested> { _, _ -> Decision(state = TasksSlice(), work = works.load()) }
```

The host installs all three. The refresh capability has nothing to show, so the host only keeps it installed:

```kotlin
@Suppress("UnusedPrivateProperty")
private val refresh = install(dashboardRefresh())
```

### How a signal travels

- The runtime handles a signal right after the fact that sent it, before the next fact from the queue. The neighbours see the news within the same pass.
- Every capability that handles the signal receives it, in the order of installation.
- The answer of a work is a signal too, and it reaches every capability that handles it, not only the owner of the work. A header that shows the number of likes can listen to `LikeSaved` of the like capability directly. Don’t forward an answer as a new signal.
- A capability sends only its own signals: the compiler refuses a neighbour’s signal in `Decision(signal = …)`.

### When a signal is a bug

- **Nobody handles it.** A signal without a handler is an `UnhandledFact` violation. Add the neighbour’s reaction in the same change as the signal.
- **It loops.** A chain of signals deeper than 8 is a `SignalCycle` violation. One of the reactions in the loop must return a decision without a signal.
- **It goes to yourself.** Change your own slice in the same decision instead. A signal to yourself costs a pass and brings the chain closer to the limit.

### Sharing state for the UI

Two capabilities that show something together don’t exchange their slices. A projection joins them for the screen, see [Projections](Projections). The capabilities stay independent, and only the UI model knows both.

## From the host

The host sends a signal of its own with `signal(…)`: the result of another screen, a push notification, an event of the system. It is `protected` in `CapsaViewModel` and `CapsaComposable`, so only the host decides what comes in:

```kotlin
data class PhotoPicked(val uri: String) : Signal

class AvatarViewModel(ports: AvatarPorts) : CapsaViewModel() {
    val state: StateFlow<AvatarSlice> = install(avatar(ports))

    fun onPhotoPicked(uri: String) = signal(PhotoPicked(uri))
}
```

The avatar capability reacts to `PhotoPicked` with `onSignal`, like to any other signal. The lambda of `rememberCapsa` gives the screen a `CapsaHandle`, and the screen calls `handle.signal(…)` there.

## Between screens

Two screens have two runtimes, and a fact of one never reaches the other. They share a source in the app instead: a repository with a `StateFlow`, a store, a database. Each screen sees it through its own port.

The notes of the demo show it with two screens. The details star a note in the store:

```kotlin
class NoteViewModel(id: Int) : CapsaViewModel() {
    val state: StateFlow<NoteSlice> = install(
        noteDetails(NotePorts(note = { Backend.notes.note(id) }, setStarred = { Backend.notes.setStarred(id, it) })),
    )
}
```

The list watches the same store from its bootstrap, so the star is there when the user comes back:

```kotlin
context(_: CapabilityScope)
fun notesList(ports: NotesPorts): Capability<NotesSlice> = capability<NotesSlice, NotesIntent, NotesSignal>(name = "notes", initial = NotesSlice()) {
    val works = object {
        // The subscription lives while the list is on the back stack, so a change on the details screen is here on return.
        fun watch() = stream(key = WATCH, onError = { NotesFailed }, policy = WorkPolicy.KeepExisting) { ports.notes().map(::NotesChanged) }
    }

    bootstrap { state -> Decision(state = state, work = works.watch()) }
    onSignal<NotesChanged> { state, changed -> Decision(state = state.copy(notes = Load.Loaded(changed.notes))) }
    onSignal<NotesFailed> { state, _ -> Decision(state = state.copy(notes = Load.Failed)) }
    onIntent<NoteClicked> { state, clicked -> Decision(state = state, effect = OpenNote(clicked.id)) }
}
```

Neither screen knows the other. The list opens the details with the effect `OpenNote`, and the navigation of the app carries the id, see [Effects](Effects).

- **State or event.** State that a later screen must see at once is a `StateFlow`: the list gets the current notes the moment it subscribes. An event is a `SharedFlow` with a buffer, and a screen that isn’t subscribed at that moment misses it.
- **One way.** Let the data flow in one direction. The runtime catches a loop of signals inside a screen, but not a loop between two screens through a shared source.
- **Domain types.** The shared source speaks in data, such as `Note`, never in facts. Each screen turns the data into its own signal in its work.

## Read next

[Ports and wiring](Ports-and-wiring) builds the ports that connect a screen to a shared source. [Capabilities and slices](Capabilities-and-slices#one-owner-per-intent) explains the one owner of an intent. The CSA wiki covers the boundaries in [Boundaries](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Boundaries) and the single bus in [Five rules](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Five-rules).
