# Ports and wiring

A port is what a capability needs from the outside world, written as a small class of functions. The capability calls the port inside its works and knows nothing about the network, the database, or the DI container behind it. The host builds the ports from your data layer, and a test builds them from lambdas.

## A port

The like of the demo needs one call: save the like and get the new count back.

```kotlin
class LikePorts(val setLiked: suspend (liked: Boolean) -> Int)

private val SAVE = WorkKey("save")
private val retry = Retry(times = 3, delay = 500.milliseconds, factor = 2.0)

context(_: CapabilityScope)
fun likes(ports: LikePorts, likes: Int = 0): Capability<LikeSlice> =
    capability<LikeSlice, LikeIntent, LikeSignal>(name = "likes", initial = LikeSlice(likes = likes)) {
        val works = object {
            fun save(liked: Boolean) = work(key = SAVE, onError = { LikeFailed }, retry = retry) { LikeSaved(ports.setLiked(liked)) }
        }
        // The reactions follow.
    }
```

A port follows a few rules:

- **Function properties, one per call.** `suspend` functions for requests, functions that return a `Flow` for subscriptions: `val notes: () -> Flow<List<Note>>`. The runtime calls a stream’s block on every start, so each start gets a fresh flow.
- **Domain types only.** A port takes and returns data: `Int`, `Note`, `List<String>`. It never returns a fact. The work turns the answer into a signal of its capability.
- **Only what the capability uses.** A port with one function beats a whole repository: a reader sees what the capability does, and a test fakes one lambda.
- **The clock is a port too.** A reaction reads no clock, so a timer gets the time through a port such as `nowMillis: () -> Long`, see [Streams](Streams).

The port lives in the capability’s file, next to its slice, facts, and keys. The note details of the demo need two calls, and the screen fixes the id of the note in them:

```kotlin
/** The details see one note through this port and change it there. The list watches the same source. */
class NotePorts(val note: () -> Flow<Note>, val setStarred: suspend (starred: Boolean) -> Unit)
```

## Wiring

The host creates the capabilities, so it wires the ports. The demo wraps the functions of its fake server in lambdas:

```kotlin
class NoteViewModel(id: Int) : CapsaViewModel() {
    val state: StateFlow<NoteSlice> = install(
        noteDetails(NotePorts(note = { Backend.notes.note(id) }, setStarred = { Backend.notes.setStarred(id, it) })),
    )
}
```

A real app gets the services from its data layer. Let the view model take them in its constructor and build the ports itself:

```kotlin
interface LikeApi {
    suspend fun setLiked(postId: String, liked: Boolean): Int
}

class LikeViewModel(postId: String, api: LikeApi) : CapsaViewModel() {
    val like: StateFlow<LikeSlice> = install(likes(LikePorts { liked -> api.setLiked(postId, liked) }))
}
```

The capability doesn’t know about the post id: the port already speaks about this one post.

### Any DI container

Capsa needs nothing from your container. It creates the view model the way it creates any other: Hilt with an `@Inject` constructor, Koin with its `viewModel { }` definition, kotlin-inject, or a factory you write by hand. The view model takes the services, and the ports and capabilities stay plain constructor calls inside it.

A `CapsaComposable` takes its dependencies through its constructor the same way. On Android, pass it the `Application` or the services, never the activity: the runtime outlives the activity, see [Hosting](Hosting).

### Why only a host creates a capability

A capability is a function with the context parameter `CapabilityScope`. `CapsaViewModel`, `CapsaComposable`, the lambda of `rememberCapsa`, and the test harness provide that scope. The UI and the data layer don’t, so they can’t create a capability, and all the wiring of a screen stays in one place: its host.

## Testing with ports

A test passes lambdas instead of services and controls every answer:

```kotlin
@Test
fun `a failed request shows the error`() = runTest {
    val search = inCapabilityScope { search(SearchPorts { error("offline") }) }
    val harness = capsaHarness(search)

    harness.append(QueryChanged("app"))
    harness.advanceTimeBy(300.milliseconds)

    assertEquals(Load.Failed, harness.stateOf(search).results)
}
```

You need no mock library: a port is a constructor with functions. [Testing](Testing) has more.

## Read next

[Communication](Communication) lets two screens share a source through their ports. [Hosting](Hosting) shows how long a host and its ports live. The CSA wiki explains ports and wiring in [Boundaries](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Boundaries).
