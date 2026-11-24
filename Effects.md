# Effects

An effect is a command for the host: open a screen, show a snackbar, send an analytics event. A capability decides that it must happen, and the host does it. So the capability stays a pure function, knows no router and no snackbar, and a test checks a command as a plain value.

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

`effect` takes one effect, `effects` a list. The runtime hands them to the host after the reaction returns, before it cancels and starts works. The effects of one decision keep their order.

An effect says what must happen, not how: `ShowLikeError`, not `ShowSnackbar("Couldn’t save the like")`. The screen picks the words, and the capability stays free of texts and platform types. An effect that carries data names it in domain terms: `data class OpenNote(val id: Int) : Effect`.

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

`LikeContent` stands for your own composable that draws the like: the demo keeps its version private to the screen.

`effectHandlers { on<E> { … } }` registers one handler per effect class. A handler for a supertype takes all of its subtypes. The rules match those of reactions. A handler for a supertype and one for its subtype fail at once on the JVM and Android, and an effect that matches two handlers fails when it arrives.

- **Effects wait for the screen.** Below `STARTED` the screen stops collecting, and the effects stay in a buffer. A navigation effect from the background runs when the screen comes back, and nothing gets lost during a rotation.
- **One consumer.** `effects` is a queue with one reader. Collect it once per screen: two collectors split the effects between them.
- **Handlers are synchronous.** The next effect waits until the handler returns. For async work, launch a coroutine in the handler, as the snackbar above does, or better, describe the work in the capability.
- **A missing handler is a bug.** An effect without a handler, and a handler that throws, go to the error policy: a debug build crashes, a release build logs the error and goes on with the next effects. See [Errors and crash-free release](Errors-and-crash-free-release).

The collector of `effects` also makes the screen visible, the same as a collector of a slice, see [Streams](Streams#when-the-screen-is-visible).

## In the host

Some effects need no UI, such as analytics or a call to a service of the app. The host handles them itself, and the screen never sees them. A `CapsaViewModel` or a `CapsaComposable` overrides `handleEffects`:

```kotlin
class NotesViewModel(ports: NotesPorts, private val analytics: Analytics) : CapsaViewModel() {
    val state: StateFlow<NotesSlice> = install(notesList(ports))

    override fun EffectHandlers.Builder.handleEffects() {
        on<OpenNote> { analytics.log("note opened") }
    }
}
```

`Analytics` stands for a service of your app. The lambda of `rememberCapsa` calls `handleEffects { … }` instead. An effect with a handler in the host stops there. Every other effect goes on to `effects` for the screen, so a screen with all its effects handled in the host collects nothing.

### When a handler in the host fails

A handler from `handleEffects` that throws goes to `onEffectFailed`. By default it hands the error to the error policy. An override can turn the failure into a signal, so a capability shows it to the user:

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

The note capability reacts to `ShareFailed` with `onSignal`, like to any other signal: a signal that nobody handles is a violation. `Share` stands for the share sheet of your app. The lambda of `rememberCapsa` takes such a handler with `onEffectFailed { effect, error -> … }`, but it has no `signal` there: a screen that turns failures into signals takes a `CapsaComposable` class. The pipeline goes on either way, with the next effect.

## Without Compose

`CollectEffects` needs Compose. A host of another UI, such as SwiftUI, gets the same `CapsaEffects` object and does two things itself:

- It collects `effects.flow` while the screen is on screen. That collection makes the screen visible.
- It calls `effects.fail(error)` when its handler fails, so the error policy of Capsa sees the failure.

## Effect, work, or signal?

| You need | Use |
|---|---|
| A request to the server, a read from a database | A work: it answers with a signal, see [Work and cancellation](Work-and-cancellation) |
| A command that only the host can carry out: navigation, a snackbar, a share sheet, analytics | An effect |
| News for another capability of the screen | A signal, see [Communication](Communication) |

An effect never comes back as a fact. When the host must report a result, such as a picked photo, it sends a signal with `signal(…)`, see [Communication](Communication).

## Read next

[Projections](Projections) turns slices into what the screen shows. [Testing](Testing) checks effects with `harness.effects` and `replay(…).effects`. The CSA wiki explains why side effects leave through one door in [Effects](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Effects).
