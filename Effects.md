# Effects

An effect is a command for the host: open a screen, show a snackbar, send an analytics event. The capability decides, the host does it. So the capability knows no router and no snackbar, and a test checks the command as a plain value.

## An effect

An effect is a `data object` or a `data class` that implements `Effect`. The like of the demo shows an error when the server doesn’t take the like:

```kotlin
data object ShowLikeError : Effect

onSignal<LikeFailed> { state, _ ->
    Decision(
        state = state.copy(liked = !state.liked, likes = state.likes + if (state.liked) -1 else 1),
        effect = ShowLikeError,
    )
}
```

`effect` takes one effect, `effects` a list. The runtime hands them to the host after the reaction returns, before it cancels and starts works, and in their order.

<table>
  <tr>
    <th>Android</th>
    <th>iOS</th>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/like-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/like-android.webp" width="280" alt="The like screen on Android: the server goes offline, a tap turns the heart red at once, and after the retries the like rolls back and a snackbar says it couldn’t save"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/like-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/like-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/like-ios.webp" width="280" alt="The like screen on iOS: the same rollback and the same message"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/like-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
  </tr>
</table>

<sub>The capability sends <code>ShowLikeError</code>, and the screen turns it into a snackbar. Click a video to watch it in full size.</sub>

Name what must happen, not how: `ShowLikeError`, not `ShowSnackbar("Couldn’t save the like")`. The screen picks the words. An effect that carries data names it in domain terms: `data class OpenNote(val id: Int) : Effect`.

## On the screen

`CollectEffects` from `capsa-compose` handles the effects of a screen while it is at least `STARTED`. The like screen shows a snackbar:

```kotlin
@Composable
fun LikeScreen() {
    val like = rememberCapsa { LikeCapsule(this, Backend.likes) }
    val ui by like.ui.collectAsStateWithLifecycle()
    val snackbar = remember { SnackbarHostState() }
    val scope = rememberCoroutineScope()
    CollectEffects(
        like.effects,
        effectHandlers {
            on<ShowLikeError> { scope.launch { snackbar.showSnackbar("Couldn’t save the like") } }
        },
    )
    Scaffold(snackbarHost = { SnackbarHost(snackbar) }) { LikeContent(ui, onIntent = like::send) }
}
```

`LikeContent` stands for your own composable that draws the like.

`effectHandlers { on<E> { … } }` registers one handler per effect class, and a handler for a supertype takes all of its subtypes. As with reactions, a handler for a supertype next to one for its subtype fails at once on the JVM and Android, and an effect that matches two handlers fails when it arrives.

- **Effects wait for the screen.** Below `STARTED` the effects stay in a buffer. A navigation effect from the background runs when the screen comes back, and nothing gets lost during a rotation.
- **One consumer.** `effects` is a queue with one reader. Collect it once per screen: two collectors split the effects between them.
- **Handlers are synchronous.** The next effect waits until the handler returns. For async work, launch a coroutine, as the snackbar above does, or better, describe the work in the capability.
- **A missing handler is a bug.** An effect without a handler, and a handler that throws, go to the error policy: a debug build crashes, a release build logs the error and goes on with the next effects. See [Errors and crash-free release](Errors-and-crash-free-release).
- **Collecting makes the screen visible**, the same as collecting a slice, see [Streams](Streams#when-the-screen-is-visible).

## In the host

Some effects need no UI, such as analytics. The host handles them itself: a `CapsaViewModel` or a `CapsaComposable` overrides `handleEffects`:

```kotlin
class NotesViewModel(ports: NotesPorts, private val analytics: Analytics) : CapsaViewModel() {
    val state: StateFlow<NotesSlice> = install(notesList(ports))

    override fun EffectHandlers.Builder.handleEffects() {
        on<OpenNote> { analytics.log("note opened") }
    }
}
```

`Analytics` stands for a service of your app. The lambda of `rememberCapsa` calls `handleEffects { … }` instead. An effect with a handler in the host stops there, and every other effect goes on to the screen. A screen whose effects the host handles collects nothing.

### When a handler in the host fails

A handler from `handleEffects` that throws goes to `onEffectFailed`, which hands the error to the error policy. An override can turn the failure into a signal for a capability to show:

```kotlin
data class ShareNote(val title: String) : Effect
data object ShareFailed : Signal

class NoteViewModel(ports: NotePorts, private val share: Share) : CapsaViewModel() {
    val state: StateFlow<NoteSlice> = install(noteDetails(ports))

    override fun EffectHandlers.Builder.handleEffects() {
        on<ShareNote> { share.text(it.title) }
    }

    override suspend fun onEffectFailed(effect: Effect, error: Exception) {
        if (effect is ShareNote) signal(ShareFailed) else super.onEffectFailed(effect, error)
    }
}
```

The note capability reacts to `ShareFailed` with `onSignal`: a signal that nobody handles is a violation. `Share` stands for the share sheet of your app. The pipeline goes on with the next effect either way.

The lambda of `rememberCapsa` takes `onEffectFailed { effect, error -> … }` too, but has no `signal` there. To turn failures into signals, use a `CapsaComposable` class.

## Without Compose

A host of another UI, such as SwiftUI, gets the same `CapsaEffects` object and does two things itself:

- It collects `effects.flow` while the view is on screen. That collection makes the screen visible.
- It calls `effects.fail(error)` when its handler fails, so the error policy sees the failure.

## Effect, work, or signal?

| You need | Use |
|---|---|
| A request to the server, a read from a database | A work: its result comes back as a signal, see [Work and cancellation](Work-and-cancellation) |
| A command that only the host can carry out: navigation, a snackbar, a share sheet, analytics | An effect |
| News for another capability of the screen | A signal, see [Communication](Communication) |

An effect never comes back as a fact. To report a result, such as a picked photo, the host sends a signal, see [Communication](Communication#from-the-host).

## Read next

[Projections](Projections) turns slices into the UI model of the screen. [Testing](Testing) checks effects with `harness.effects` and `replay(…).effects`. The CSA wiki explains why a capability describes effects instead of performing them in [Effects](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Effects).
