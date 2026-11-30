# Releasing

For those who work on Capsa itself. To use Capsa in an app, start at [Installation](Installation).

## Release a version

1. Add a `## X.Y.Z` section to the top of `CHANGELOG.md`. Each item starts with an emoji and a **bold** first phrase about what the user gets, without internals.
2. Run Actions → Release → Run workflow on `master` with the version, or:

```sh
gh workflow run release.yml -f version=X.Y.Z
```

The `changelog` field of the workflow replaces the section of `CHANGELOG.md` when you fill it.

One SemVer covers the whole repository: every Maven module and the plugin for agents. The tag is `vX.Y.Z`. Until `1.0.0` every version is a preview, and the API may still change.

## What the run does

`release.yml` runs on `macos-latest`: only macOS builds the iOS and macOS artifacts. In order:

1. **Checks the version.** The run starts from `master` only, the version must look like `0.99.0` or `1.0.0-rc.1`, and its tag must not exist yet. `plugin.json` and `marketplace.json` must pin no other version.
2. **Builds and tests** every library with `-PcapsaVersion`, runs detekt, ktlint, and the coverage bound.
3. **Runs the full benchmarks** against the baseline of the runner’s processor. A release more than 25 % slower stops here.
4. **Publishes every module to Maven Central** and waits until `repo1.maven.org` serves `capsa-core`.
5. **Creates the tag and the GitHub release** `Capsa X.Y.Z` with the notes and `capsa-skills.zip`, the archive that `tools/install-skills.sh` downloads. A `0.x` version or a version with a suffix goes out as a pre-release.
6. **Writes the version** into the dependency block of both READMEs and of the [Installation](Installation) page, and pushes them. A version with a suffix, such as `1.0.0-rc.1`, leaves them alone. If the wiki refuses the push, the run only warns, and you update `Installation` by hand.

The demo app ships nowhere, so the release leaves it out. CI builds it on every push.

## Secrets

| Secret | What for |
|---|---|
| `MAVEN_CENTRAL_USERNAME`, `MAVEN_CENTRAL_PASSWORD` | The token of the Central Portal for the `com.mairwunnx` namespace |
| `SIGNING_KEY`, `SIGNING_PASSWORD` | The PGP key that signs the artifacts, and its password |

Without any of them the build stops before the upload. Set a secret with `gh secret set NAME`, and never write its value into a file or a log.

## When Central fails

Before the upload the run asks the Central Portal about the version. It waits for a deployment that Central still validates or publishes, and skips a version Central has already published. So a run that broke after the upload is safe to rerun.

A failed deployment stops the run. Read its errors in the [Central Portal](https://central.sonatype.com/publishing/deployments), drop the deployment there, fix the cause, and rerun.

## The plugin has no version

`plugin.json` has no `version`, so Claude Code takes the commit of the plugin’s folder, and users follow `master`. A version there would pin them to it until the next release, which is why the release refuses to run while one is set.

## Benchmarks

`kotlin/capsa-benchmarks` measures the hot paths of the runtime: a fact through one and ten capabilities, `decide` with many reactions, effects through many handlers, `WorkPolicy.Latest` under fast typing, a long `stream`, a violation report, and `combineState`. The numbers tell the order of magnitude and catch a release that got slower.

| Command, in `kotlin/` | What it does |
|---|---|
| `./gradlew :capsa-benchmarks:benchmark` | The full run on the JVM and on `macosArm64` |
| `./gradlew :capsa-benchmarks:smokeBenchmark` | One short iteration of each benchmark. CI runs it on every push, so the benchmarks keep working. Its numbers mean nothing |
| `./gradlew :capsa-benchmarks:jvmGcBenchmark` | The full JVM run with the GC profiler. The comparison reads this one |
| `python3 tools/bench_compare.py` | Compares the last `jvmGcBenchmark` run with `baseline/jvm.json` and fails when a benchmark got more than 25 % slower |

### On a phone

The JVM numbers don’t carry over to Android: ART compiles the code differently. `tools/device_bench.sh` runs `capsa-benchmarks-android` and the macrobenchmarks of the demo on a phone connected over USB, compares the microbenchmarks with the previous results of that phone, and allows 30 %. It takes about 20 minutes. The release doesn’t wait for it, so run it before a release when you want to. `--profile` also regenerates the baseline profile of the libraries. [Performance](Performance) shows the numbers.

On a phone with Magisk, first set Shell to Deny in its Superuser list: androidx.benchmark calls `su`, and MagiskSU hangs on that call while Shell has root.

### Baselines

The release compares with the baseline of its runner’s processor, `baseline/jvm-<cpu>.json`. When the runner has none yet, the release writes it instead of comparing and commits it to `master`, and the next releases compare with it.

Update a baseline on purpose only, in a commit of its own, `perf(bench): new baseline after …`, with the reason: `python3 tools/bench_compare.py --write-baseline`, plus `--baseline` for the file of a runner. Never update it to hide a slowdown.

## The autopilot

`autopilot.yml` runs Claude every Monday at 03:00 UTC on `macos-latest`. With the `update-deps` skill it moves every dependency to its newest stable version, checks the result with the full build, the iOS link, and the benchmarks against a run on the old versions, and pushes to `master`. With nothing behind, it ends without a commit.

When the update reaches Maven Central, the autopilot writes a new patch section to `CHANGELOG.md` and releases it: that’s the standing go-ahead for a patch. A section that was there before stays yours, and the autopilot never releases it.

It never moves what limits users: `minSdk`, the Kotlin API and language version, the iOS deployment target, and the JVM toolchain. Its token can’t change `.github/workflows/`, so it only lists the Actions that fell behind, and you update them by hand.

| Task | How |
|---|---|
| Start a run by hand | `gh workflow run autopilot.yml`. The report sits at the end of the log |
| Update without the autopilot | `/update-deps` in a clone, optionally with the names of the dependencies to move |
| Renew the token | The run needs `CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token`. When it expires, the run fails at its first step: make a new one and set it with `gh secret set CLAUDE_CODE_OAUTH_TOKEN` |

## Read next

[CLAUDE.md](https://github.com/MairwunNx/Capsa/blob/master/CLAUDE.md) holds the rules for code and commits. [CHANGELOG.md](https://github.com/MairwunNx/Capsa/blob/master/CHANGELOG.md) shows what each version brought.
