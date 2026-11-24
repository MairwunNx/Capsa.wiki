# Projections

A projection turns slices into the UI model of a screen. The slice keeps what the data means, a number or `Load.Failed`, and the projection makes the text: “3 open tasks”, “Couldn’t load”. It also joins the slices of several capabilities, so no capability ever reads another one’s slice.

<table>
  <tr>
    <th>Android</th>
    <th>iOS</th>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/dashboard-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/dashboard-android.webp" width="280" alt="The dashboard on Android: two tiles load the weather and the open tasks, and one button refreshes both"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/dashboard-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/dashboard-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/dashboard-ios.webp" width="280" alt="The dashboard on iOS: the same tiles and the same refresh"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/dashboard-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
  </tr>
</table>

<sub>Two capabilities, one UI model: the projection joins the weather and the tasks. Click a video to watch it in full size.</sub>

## One slice

`mapState` turns one slice into a UI model. The like screen turns the number of likes into a label:

```kotlin
data class LikeUi(val liked: Boolean, val label: String)

fun LikeSlice.toUi() = LikeUi(liked = liked, label = if (likes == 1) "1 like" else "$likes likes")

class LikeCapsule(scope: CapsaScope, server: LikeServer) : CapsaComposable(scope) {
    private val like = install(likes(LikePorts(server::setLiked), likes = server.likes))
    val ui: StateFlow<LikeUi> = like.mapState(capsaScope) { it.toUi() }
}
```

The host keeps the slice private and gives the screen only `ui`. The screen then can’t depend on the slice, and the slice can change without touching the UI.

## Several slices

`combineState` joins two to four slices. The dashboard of the demo shows two tiles and one button, each from a different capability:

```kotlin
data class DashboardUi(val weather: String, val tasks: String, val loading: Boolean)

/** The projection: it joins the two slices outside the capabilities, so neither reads the other. */
fun dashboardUi(weather: WeatherSlice, tasks: TasksSlice) = DashboardUi(
    weather = weather.celsius.text { "$it °C" },
    tasks = tasks.open.text { if (it == 1) "1 open task" else "$it open tasks" },
    loading = weather.celsius == Load.Loading || tasks.open == Load.Loading,
)

private fun <T> Load<T>.text(loaded: (T) -> String) = when (this) {
    Load.Loading -> "…"
    Load.Failed -> "Couldn’t load"
    is Load.Loaded -> loaded(value)
}

class DashboardViewModel(weatherPorts: WeatherPorts, tasksPorts: TasksPorts) : CapsaViewModel() {
    private val weather = install(weather(weatherPorts))
    private val tasks = install(tasks(tasksPorts))

    // The refresh button has no slice to show, only an owner that tells both tiles.
    @Suppress("UnusedPrivateProperty")
    private val refresh = install(dashboardRefresh())
    val ui: StateFlow<DashboardUi> = combineState(capsaScope, weather, tasks) { weather, tasks -> dashboardUi(weather, tasks) }
}
```

`loading` needs both slices: the button waits until both tiles have loaded. Neither capability could know that alone, and none has to.

Five or more sources don’t fit one `combineState`. Join a part of them into an intermediate projection first, then join that with the rest.

## Where the mapper lives

Write the mapper as a plain top-level function next to the screen: `LikeSlice.toUi()`, `dashboardUi(weather, tasks)`. Not in the capability, and not in the composable.

- **Not in the capability.** A capability keeps meaning. Text in a slice breaks a test with every change of wording, and a capability that formats for one screen can’t serve another.
- **Not in the composable.** A function in the composable runs on every recomposition, and a test needs Compose to reach it.
- **A plain function** is pure: the same slices give the same UI model. A test calls it with values, without a runtime:

```kotlin
@Test
fun `one task reads in the singular`() {
    val ui = dashboardUi(WeatherSlice(Load.Loaded(21)), TasksSlice(Load.Loaded(1)))
    assertEquals(DashboardUi(weather = "21 °C", tasks = "1 open task", loading = false), ui)
}
```

A mapper reads no clock, no user, and no flags. Pass what it needs as a parameter, such as a date format, or keep it in a slice.

## The rules of a projection

- **Always pass `capsaScope`.** The scope of a projection decides what happens when the mapper throws. `capsaScope` of the host crashes a debug build and logs the error in a release build. `viewModelScope` or a scope of your own crashes a release build too.
- **A failure skips one value.** When the mapper throws on a new slice, the projection keeps its last good value, and the next slice goes through the mapper again. One bad value doesn’t freeze the screen.
- **The first value comes at once.** `mapState` and `combineState` compute the first value from the current slices while the host is created, so the screen never waits for a projection. That first call runs outside the error policy: a mapper that throws on the initial slice crashes every build. Make mappers total: handle empty lists, `Load.Loading`, and `null`.
- **Projections start eagerly.** By default the subscription starts with the call, `SharingStarted.Eagerly`. It reads the slices past the visibility counter, so the projection alone doesn’t keep the screen visible. Whoever collects the projection does, see [Streams](Streams#when-the-screen-is-visible).

## Without a view model

The lambda of `rememberCapsa` hands the projection to the screen through `expose`:

```kotlin
val like = rememberCapsa {
    val like = install(likes(LikePorts(server::setLiked), likes = server.likes))
    expose(like.mapState(capsaScope) { it.toUi() })
}
val ui by like.state.collectAsStateWithLifecycle()
```

A screen with two independent parts exposes a `data class` of two projections, and each part collects its own.

## Read next

[Effects](Effects) covers what leaves a capability besides its slice. [Saving state](Saving-state) keeps a slice through the death of the process. The CSA wiki explains why the slice keeps meaning and the projection makes the text in [Projections](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Projections).
