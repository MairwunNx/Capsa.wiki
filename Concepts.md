# Concepts

Capsa has about a dozen entities, and a small screen uses four of them. This page puts them all in one table, so you can look up a word and jump to its page. The [CSA vocabulary](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Vocabulary) defines the same words without Kotlin.

## The entities

| Entity | In Capsa | What it does | More |
|---|---|---|---|
| **Intent** | `Intent` | A fact from the UI: a click, a typed letter, an item shown. Each intent has one owner on the screen | [Capabilities and slices](Capabilities-and-slices) |
| **Signal** | `Signal` | A fact from anywhere else: the answer of a work, news from a neighbour capability, a result from another screen | [Capabilities and slices](Capabilities-and-slices) |
| **Slice** | any immutable class | The state of one capability. It holds meaning, `likes: Int`, never formatted text | [Capabilities and slices](Capabilities-and-slices) |
| **Capability** | `capability<S, I, O> { … }` | A pure function from the slice and a fact to a decision, for one user scenario | [Capabilities and slices](Capabilities-and-slices) |
| **Bootstrap** | `bootstrap { state -> … }` | The first decision of a capability: the initial load and the subscriptions | [Capabilities and slices](Capabilities-and-slices#the-bootstrap) |
| **Decision** | `Decision(state = …, …)` | What a reaction returns: the new slice, works to start and cancel, effects, and signals | [Capabilities and slices](Capabilities-and-slices#decisions) |
| **Work** | `work`, `stream`, `WorkKey`, `WorkPolicy` | Async work as data. The runtime starts it, cancels it, and turns its result into a signal | [Work and cancellation](Work-and-cancellation), [Streams](Streams) |
| **Effect** | `Effect`, `CollectEffects` | A command for the host: navigate, show a snackbar, log an analytics event | [Effects](Effects) |
| **Projection** | `mapState`, `combineState` | A pure function from slices to the UI model. Formatting lives here | [Projections](Projections) |
| **Ports** | a class of lambdas | What a capability needs from the world, in its own terms | [Ports and wiring](Ports-and-wiring) |
| **Host** | `CapsaViewModel`, `rememberCapsa` | The entry point of the screen: it installs capabilities, exposes the UI model, and performs effects | [Hosting](Hosting) |
| **Slot** | `Slot<U>` | An optional typed boundary of the UI, for a shared host or a public module | [Hosting](Hosting#slot) |
| **Runtime** | `CapsaRuntime` | The engine: one queue of facts, the slices, the running works, the outbox of effects. You don’t call it: the host does | [Data flow in CSA](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Data-flow) |
| **Harness** | `capsaHarness`, `replay` | The runtime on virtual time for tests | [Testing](Testing) |

## You don’t need all of it

Start with what the screen needs and add the rest when a reason shows up:

- **Every screen:** intents, a slice, a capability, and a host. The [counter](Getting-started) stops here.
- **A request or a timer:** signals and a work or a stream.
- **Navigation or a snackbar:** an effect.
- **Text that differs from the data,** such as “1.2K likes”: a projection.
- **Calls to the data layer:** ports, so the capability stays testable without it.
- **A slot** almost never: only at a real boundary of the UI.

## One pass of a fact

1. A fact enters the queue: an intent from the UI, a signal from a work or the host.
2. The runtime takes the next fact and calls every capability that handles it, in the order of installation.
3. Each one returns a decision. The runtime stores the slice, hands the effects to the host, cancels the old works, and starts the new ones.
4. The signals of the decision go next, before the next fact from the queue.
5. Projections turn the new slices into the UI model, and the screen draws it.

One coroutine handles the facts one at a time, so a capability needs no locks. [Data flow](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Data-flow) in the CSA wiki explains why there is one queue.

## The five rules

Capsa follows the rules of CSA. The [Five rules](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Five-rules) page shows each one with a broken and a fixed example.

| # | Rule | In short |
|---|---|---|
| 1 | Slice by scenario | A capability owns a like or a search, never a block of the layout |
| 2 | The host assembles, it doesn’t think | No product conditions in the host, the projection, or a composable |
| 3 | The runtime is the only bus | A capability never imports a neighbour or reads its slice. It listens to the neighbour’s signals |
| 4 | Side effects live at the edge | A decision does no I/O and reads no clock. The host performs the effects |
| 5 | Keep the decider small | About 150 lines or 12 facts, then split the capability |

## Read next

[Capabilities and slices](Capabilities-and-slices) shows how to write a capability with every part of it. [Why](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Why) in the CSA wiki tells what problem the whole thing solves.
