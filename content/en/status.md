---
title: "Status"
weight: 40
---

# Status: v0.19.3 {#status}

What changed from v0.8.0 to v0.19.3 is in the [changelog](../changelog/). **Upgrading to
v0.18.0 is a breaking MINOR: rerun `hamadryad gen`, or your generated test fails.** From
v0.18.0 or later to v0.19.3 there is nothing to rerun unless that test fails. The sections below
describe v0.7.0, the release that added the drop-in modules.

**The purpose is faster start-up of cobra programs.** Hooks and CI tools start thousands
of times, so what a cobra program builds before it runs your code is paid thousands of
times.

| | |
| --- | --- |
| Library code | `pflag`, a port of spf13/pflag v1.1.0, and `cobra`, a port of spf13/cobra v1.10.2 onto it, plus `hamadryad gen`, `shellwords` (a POSIX word splitter for `SetArgs`) and `flagtypes` (enum and union flag values); the help and usage text is pre-built, and since v0.18.0 `gen` also records flag plans (slices S1/S2); the full compile-time tree does not exist yet |
| Latest release | [v0.19.3](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.19.3). The drop-in modules `dropin/cobra`, `dropin/pflag` and `dropin/pflag-bridge` were last released at [v0.7.0](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.7.0), so they lack the later fixes; `cobra/doc` at [cobra/doc/v0.1.0](https://github.com/go-hamadryad/hamadryad/releases/tag/cobra%2Fdoc%2Fv0.1.0) |
| Module path | `github.com/go-hamadryad/hamadryad` (import `github.com/go-hamadryad/hamadryad/pflag` and `.../cobra`) |
| Licence | BSD-3-Clause, as the fleet's default; the `cobra` files keep their Apache-2.0 headers and `cobra/NOTICE` |

## What v0.7.0 adds {#v0-7-0}

**The drop-in modules, step 4 of
[#28](https://github.com/go-hamadryad/hamadryad/issues/28)**
([#37](https://github.com/go-hamadryad/hamadryad/pull/37)). A program that imports
`github.com/spf13/cobra`, `github.com/spf13/pflag` and `github.com/spf13/cobra/doc`
switches to hamadryad by editing its `go.mod`, with no change to its code, **when it is
built from its own checkout** (see [which route to use](#which-route): most programs
should import hamadryad's own path instead). The modules
are tagged `dropin/cobra/v0.7.0`, `dropin/pflag/v0.7.0` and `dropin/pflag-bridge/v0.7.0`,
on the same commit as v0.7.0, and are verified on sum.golang.org.

Keep your `require github.com/spf13/cobra v1.10.2` (pflag v1.0.9), add two `replace`
lines with the same version on both, then run `go mod tidy`:

```
replace github.com/spf13/cobra => github.com/go-hamadryad/hamadryad/dropin/cobra v0.7.0
replace github.com/spf13/pflag => github.com/go-hamadryad/hamadryad/dropin/pflag v0.7.0
```

- **`dropin/pflag` is lean.** It never links std `flag`, so it lacks `AddGoFlag`,
  `AddGoFlagSet`, `CopyToGoFlagSet` and `ParseSkippedFlags`; a program or dependency
  that calls them does not compile against it.
- **`dropin/pflag-bridge` has upstream's methods** and links std `flag`, which costs 2
  allocations (128 B) at init and about 36 KB of binary (darwin/arm64). Point the second `replace` at it when you
  need the bridge.
- **Replacing only cobra and keeping upstream pflag also works.**
- **Allocations before `main`** (exact): upstream 1214, drop-in 1211. Most of that is
  `cobra/doc`'s dependencies; cobra alone accounts for 246.
- **Verified end to end** on 2026-12-04: `go mod tidy`, build and run through the
  default `GOPROXY` and `GOSUMDB`.

### Which route to use {#which-route}

- **Import path, the default.** Import `github.com/go-hamadryad/hamadryad/cobra` and
  `github.com/go-hamadryad/hamadryad/pflag` and `require github.com/go-hamadryad/hamadryad v0.7.0`,
  with no `replace`. This is the only route for a program that its users install with
  `go install …@latest` or any `go install module@version`: that command refuses a
  module whose `go.mod` holds a `replace` directive. It rules the drop-in modules out for
  most of the fleet's CLIs, fwimg included.
- **Drop-in modules, the exception.** Use the `replace` lines only for a program built
  from its own checkout whose dependencies themselves import `spf13/cobra` or
  `spf13/pflag`, so that one `replace` switches the whole dependency graph.
- **The drop-in modules cannot be imported under their own path**, because their
  `go.mod` declares `github.com/spf13/cobra` (or `/pflag`): they only work as the right
  side of a `replace`.

If a checkout build is wanted but a `replace` cannot be committed, the design lists the
options (an uncommitted `-modfile`, a `go.work`):
[design/drop-in-modules.md](https://github.com/go-hamadryad/hamadryad/blob/main/design/drop-in-modules.md).

## What v0.6.0 adds {#v0-6-0}

**`pflag.CommandLine` and every package-level function of pflag v1.1.0, and cobra merges
`CommandLine` as upstream does** (step 2 of
[#28](https://github.com/go-hamadryad/hamadryad/issues/28);
[#35](https://github.com/go-hamadryad/hamadryad/pull/35)).

- **The std `flag` bridge is a sub-package**, `github.com/go-hamadryad/hamadryad/pflag/goflag`:
  `AddGoFlag`, `AddGoFlagSet`, `CopyToGoFlagSet`, `PFlagFromGoFlag` and
  `ParseSkippedFlags`. `AddGoFlag`, `AddGoFlagSet` and `CopyToGoFlagSet` are functions
  taking the `*pflag.FlagSet` first, not methods. Strict drop-in parity for the bridge is
  provided by the drop-in modules (`dropin/pflag-bridge`, v0.7.0).
- **Why a sub-package.** Importing std `flag` in pflag cost every binary 2 allocations
  before `main` (the `flag` package's init) and 53 KB. Now `pflag` and `cobra` never link
  std `flag`, and a test gates it. A hook-shaped binary stays at 271 mallocs before
  `main`, the same as v0.5.2, and grows by 80 B stripped.
- **Start-up allocations are unchanged** from v0.5.1: hook 46, fwimg `--version` 127,
  `--help` 505, `info x` 131 (upstream cobra 125, 228, 691, 232).

**Pilot evidence.** fleettools v0.215.0 moved 11 of its hooks to hamadryad v0.5.1. Per
hook start they make 35 to 78 allocations, against 54 to 163 with cobra; the full table
is in
[hamadryad#28](https://github.com/go-hamadryad/hamadryad/issues/28#issuecomment-7380918096).
Wall time has not been measured yet.

## What cobra/doc v0.1.0 adds {#cobra-doc}

**A nested module, `github.com/go-hamadryad/hamadryad/cobra/doc`**, with the man,
markdown, reST and yaml generators ([#29](https://github.com/go-hamadryad/hamadryad/pull/29)).
Its output is byte-identical to upstream cobra v1.10.2 `doc`. CI also builds it the way a
consumer does, without the `replace`. File names come from the command path, unsanitised,
as upstream's do; the README says so.

## What v0.5.2 fixes {#v0-5-2}

**pflag help text prints `(default …)` exactly as upstream, case for case**, including
when a program overwrites `Flag.DefValue`
([#33](https://github.com/go-hamadryad/hamadryad/pull/33)). The per-type allocation test
now subtracts the shared define-and-parse cost.

## What v0.5.1 adds {#v0-5-1}

**The default `__complete` and `completion` commands are not built when argv cannot
reach them** ([#32](https://github.com/go-hamadryad/hamadryad/pull/32)); no new API.
Counted with `testing.AllocsPerRun`, `RootCmd` plus one run:

| start-up | upstream cobra v1.10.2 | v0.4.3 | v0.5.1 |
| --- | ---: | ---: | ---: |
| fwimg-shaped `--version` | 228 | 133 | 127 |
| `--help` | 691 | 511 | 505 |
| `info x` | 232 | 140 | 131 |
| replystamp-shaped hook | 125 | 53 | 46 |

83,200 two-`Execute` sequences compared with upstream are all identical. **Wall time was
not measured** (the machine load was too high), so no speed-up is claimed, only fewer
allocations.

## What v0.5.0 adds {#v0-5-0}

**pflag gains the IP, bytes, time and text types**
([#31](https://github.com/go-hamadryad/hamadryad/pull/31)): `IP`, `IPSlice`, `IPMask`,
`IPNet`, `IPNetSlice`, `BytesHex`, `BytesBase64`, `Time` and `TextVar`, with their
`P`/`Var`/`VarP` forms, the `Get*` getters and `ParseIPv4Mask`, ported from spf13/pflag
v1.1.0. They are checked against upstream by differential tests and a 200,000-pair
differential fuzz, with 0 differences. Defining and parsing one flag of each type
allocates 5 fewer than upstream (for example `IP` 12 to 7; exact `AllocsPerRun`, oracle
`TestDesign5Allocs`).

## Still missing {#missing}

Tracked in [hamadryad#28](https://github.com/go-hamadryad/hamadryad/issues/28): the
compile-time tree (step 5; slices S1 and S2, the generated flag plans, shipped in
v0.18.0, so what is missing is the later slices;
design [#30](https://github.com/go-hamadryad/hamadryad/issues/30)).

## What v0.4.3 fixes {#v0-4-3}

**The last 2 sequences that still differed from upstream in v0.4.2; no new API.**

`RemoveCommand` now builds a new list from empty on every call, as upstream does, even
when nothing is removed
([#26](https://github.com/go-hamadryad/hamadryad/pull/26)). Before, a by-value copy
could keep sharing its original's children array: the copy's `AddCommand` overwrote the
original's new child, and the original's in-place sort reordered the copy. The same
adversarial comparison finds 0 differing sequences of up to five operations.

The old fast path kept the list where upstream builds a new one, which made start-up
cheaper than upstream's. Counted with `testing.AllocsPerRun`, for a root with n
children and one `Execute`:

| n children | v0.4.2 | v0.4.3 |
| ---: | ---: | ---: |
| 0 | 23 | 22 |
| 1 | 36 | 38 |
| 3 | 39 | 41 |
| 5 | 41 | 42 |

## What v0.4.2 fixes {#v0-4-2}

**The copy race of v0.4.0, and two fidelity gaps that v0.4.1 also had; no new API.**

- **A by-value copy of the `completion` command no longer races with its first read**
  ([#22](https://github.com/go-hamadryad/hamadryad/issues/22)). The first read of the
  shells used to add them to the `completion` command itself. It now builds them into
  the lazy state only, and the padding lengths are written on the `completion` command
  when it is set up, at the same point as upstream's `AddCommand` wrote them. No read
  writes a `Command`. The `-race` test `TestCopyDuringFirstReadDoesNotRace` reported 6
  races on v0.4.1 and passes on v0.4.2.
- **Padding after `ResetCommands`** of the `completion` command, before or after its
  first read, matches upstream. A help topic added afterwards is padded to 25 columns,
  as upstream's is, not 12.
- **The order of the shells** follows upstream when `EnableCommandSorting` is toggled
  and the command is copied: insertion order for walks such as `DebugFlags` until a
  sorted read, then sorted for everyone, copies included.

Two adversarial reviews compared every sequence of up to four operations on the
`completion` command and its copies with upstream. 767 sequences differed on v0.4.1
and 2 on v0.4.2; neither of the 2 is new in v0.4.2, and both come from `RemoveCommand`
(spare capacity shared with a by-value copy), fixed in v0.4.3. Start-ups that never read the
`completion` command's children run the same code as in v0.4.1; the first read of the
shells allocates one more four-pointer slice, and later reads allocate nothing.

## What v0.4.1 fixes {#v0-4-1}

**Four drop-in fidelity defects of v0.4.0, no new API.** An adversarial review compared
the lazily built completion shells with upstream cobra v1.10.2 and found four cases where
they differed; each is now an oracle test against upstream.

- `HasSubCommands` is false once every shell of the `completion` command is removed.
- The command-group check runs on the `completion` command under completion.
- Copying the `completion` command by value passes `go vet` copylocks. A copy taken before
  the first read sees the four shells plus what was added to it, sorted on every call; a
  copy taken after keeps its own list whatever the owner did since; after the owner's
  `ResetCommands`, a copy taken before still reads the shells and the owner stays empty.
- Renaming the root before the first read no longer changes the shells'
  `CommandPathPadding` (26, not 40).

**Allocations (exact), fwimg, `RootCmd` plus one run.** The fixes cost one to two
allocations per command.

| fwimg | v0.3.0 | v0.4.0 | v0.4.1 |
| --- | ---: | ---: | ---: |
| build (`RootCmd`) | 113 | 111 | 111 |
| `--version` | 225 | 164 | 165 |
| `info` | 212 | 151 | 152 |
| `--help` | 536 | 515 | 517 |

**Wall time is within the A/A floor.** CI run
[46658249464](https://github.com/go-hamadryad/hamadryad/actions/runs/46658249464), fwimg
`--version` medians in µs: v0.3.0 build 1945, v0.4.1 1917, pre-built 1924; the A/A twin
differs by 42 µs.

**One race remained**, fixed in v0.4.2: copying the `completion` command by value while
another goroutine made its first read was a data race, because the first read built the
shells into it ([#22](https://github.com/go-hamadryad/hamadryad/issues/22)).

## What v0.4.0 adds {#v0-4-0}

**Fewer allocations at start-up, no new API.** The four shell sub-commands of the
`completion` command (bash, zsh, fish, powershell), with their flags and long texts,
were built at every start-up and read by almost no run. They are now built on the first
read of the children, so `Find`, help, `Commands()` and a tree walk see the same tree as
before. `__complete`'s Use and Long are constants, and `AddCommand` and `RemoveCommand`
take the command-path length without building the string.

- **Concurrent reads are race-free** (a by-value copy during the first read raced until
  v0.4.2, #22). A first version cached `CommandPath`; a write on read makes
  concurrent reads of one tree race, which upstream's do not, so the cache was removed.
  The lazy children are built under a `sync.Once` per command. The `-race` test
  `TestConcurrentReadsOfOneTreeDoNotRace` reads the path and the children of one executed
  tree from 8 goroutines; it failed on the cached version.
- **Allocations (exact), v0.3.0 to v0.4.0.**

  | fwimg, `RootCmd` plus one run | v0.3.0 | v0.4.0 |
  | --- | ---: | ---: |
  | `--version` | 225 | 164 (-27 %) |
  | `info` | 212 | 151 (-29 %) |
  | `--help` | 536 | 515 |

  In CI, `RootCmd` / `RootCmd`+`--help`: replystamp 25 / 161 to 24 / 103; lz4c
  14 / 100 to 14 / 97.
- **Wall time is within the A/A floor, not slower.** CI run
  [46506608058](https://github.com/go-hamadryad/hamadryad/actions/runs/46506608058), one
  core, 400 interleaved rounds, `--version` medians in µs, the last column being the same
  v0.4.0 code built a second time:

  | pilot | upstream cobra | v0.3.0 | v0.4.0 | v0.4.0 (A/A twin) |
  | --- | ---: | ---: | ---: | ---: |
  | fwimg | 1282 | 1253 | 1247 | 1241 |
  | replystamp | 2112 | 2102 | 2086 | 2106 |
  | lz4c | 1711 | 1671 | 1679 | 1675 |

  v0.4.0 differs from v0.3.0 by -6, -16 and +8 µs, while the two builds of the same code
  differ by up to 20 µs. The gain is the allocation count, which a larger host program
  pays for in GC, not wall time.

## What v0.3.0 adds {#v0-3-0}

**`hamadryad gen [DIR]`** pre-renders the **help and usage text** of a CLI and nothing
else: the command tree is still built at run time, and completion and `--version` are
not pre-built. Say so plainly: this is the first slice, not the compile-time tree.

- **What it does.** It runs the CLI's own `RootCmd()` at generation time, renders the
  default help and usage of every command, and writes them as immutable tables to
  `zz_hamadryad_prebuilt.go`, next to a generated test, `zz_hamadryad_prebuilt_test.go`.
  Run `go run github.com/go-hamadryad/hamadryad/cmd/hamadryad gen .` in the CLI's main
  package; the CLI must be built against hamadryad's `cobra` (a `go.mod` `replace`).
- **The `hamadryad` build tag.** Both generated files carry `//go:build hamadryad`. A
  build without `-tags hamadryad`, or against upstream cobra, is unchanged; build with
  `-tags hamadryad` to use the tables.
- **Since v0.17.0 and v0.19.0.** The bullet above is how v0.3.0 behaved. Since v0.17.0, a
  CLI that imports hamadryad's `cobra` by its path gets the tables file on by default
  (`-tags hamadryad_notables` switches it off). When that CLI does not resolve to
  hamadryad's `cobra` both with and without `-tags hamadryad`, the file stays opt-in;
  since v0.19.0 `hamadryad gen` then warns on its stderr, and the file's header records
  why, with no path of your machine. The drop-in route still needs `-tags hamadryad`.
- **Staleness is checked by signature, with a live fallback.** At run time each command
  carries a 64-bit signature of everything the default help and usage functions read
  (its text, its children as listed, its flags and their defaults). The table is used
  only while the signature equals the recorded one; otherwise, and for a custom template
  or function, or an unknown command, help renders live exactly as before. A stale table
  can never print stale text, it only stops helping. The generated test also fails when
  the tables differ from what `RootCmd()` renders, and when `--help` differs with the
  tables on and off. Since v0.19.3 a changed `go.mod` or `go.sum` alone no longer fails it.
- **Measured on the lz4c pilot** (CI run
  [46495262879](https://github.com/go-hamadryad/hamadryad/actions/runs/46495262879), job
  `start-up pilots (lz4c)`, one core, 400 interleaved rounds, medians, two blocks):

  | cell | cobra | hamadryad | with tables | A/A twin |
  | --- | --- | --- | --- | --- |
  | `--help` | 1273 / 1264 µs | 1261 / 1265 µs | **1222 / 1220 µs** | 1214 / 1215 µs |
  | `--version` | 1258 / 1256 µs | 1246 / 1261 µs | 1246 / 1246 µs | 1237 / 1240 µs |
  | real run | 1267 / 1261 µs | 1267 / 1261 µs | 1257 / 1257 µs | 1255 / 1252 µs |

  The A/A floor (the same code built twice) is about 15 µs, so only `--help`, about
  40 µs faster than hamadryad, is a measured gain; `--version` and the real run are
  within the floor, not faster. `RootCmd` plus `--help` allocates 119 times with
  cobra, 100 with hamadryad and 52 with tables.

## What v0.2.0 adds {#v0-2-0}

- **`cobra`**, a verbatim port of spf13/cobra v1.10.2 on our `pflag`: the command,
  args, completion and flag-group surface, with `text/template` still rendering help
  and usage. It is **not faster yet**: the compile-time tree and a template-free help
  are the next slices. Differences: no package-level `pflag.CommandLine` is merged
  into the root, on Windows the "started by Explorer" check uses `syscall` instead of
  `mousetrap` (zero third-party dependencies), and the `doc` generators are not ported.
- **Tested against upstream**: the `oracle/` module runs the same command trees,
  completion requests and shell generators through upstream cobra and through the
  port and compares output, errors and stderr. A mutation sweep of the seven cobra
  files made 335 mutations: 314 caught by an assertion, 16 caught only by a panic
  (indexing and lazy-initialisation guards), none survived.
- **Registration allocations** of the slice and map definers fell from v0.1.1
  (`StringSlice` 8 to 7, the generic slices 9 to 7, `StringToString` 12 to 9); each is
  one above v0.1.0, the result string of `String()` formatted at registration, and for
  the map the sorted keys.

## What v0.1.0 contains {#v0-1-0}

- **`pflag`**: `FlagSet`, `Flag`, `Value`, parsing, usage output and normalized names,
  with the bool, string, int, count, duration, `func` and `boolfunc` flags; string
  slices and arrays; int8 to int64, uint to uint64, float32 and float64; slices of
  int, int32, int64, uint, float32, float64, duration and bool; and the maps
  `stringToInt`, `stringToInt64` and `stringToString`.
- **Not in it**: the IP, text and bytes types, the package-level `CommandLine`
  functions, and the cobra core (commands and the compile-time tree).
- **One deliberate difference**: `stringToInt` and `stringToInt64` print their pairs
  in sorted key order; upstream prints them in random map order.
- **`Flag.DefValue` of the scalar types is formatted at first use, with no visible
  difference** (v0.1.1; v0.1.0 formatted it from the variable and differed from upstream
  when a variable was written, or shared by two flags, before help). The flag keeps the
  default value the definer gave, typed, and the text is the one upstream shows in every
  case. Registration allocations, measured with `testing.AllocsPerRun` (a whole run is
  `NewFlagSet` plus one definer):

  | definer | eager | scalar defaults lazy |
  | --- | --- | --- |
  | `Int`, `Int64`, `Float64`, `Duration` | 5 | 4 |
  | `String`, `Bool` | 4 | 4 |
  | `StringSlice` | 8 | 8 |
  | `IntSlice` | 9 | 9 |
  | `StringToString` | 12 | 12 |

  Slices, maps and custom `Value`s are formatted at definition, as upstream does, because
  their text can depend on state the caller writes.
- **A differential oracle**: the `oracle/` module holds upstream pflag v1.1.0
  verbatim, and the same argument vectors run through both; getters, values, errors
  and usage text are compared.
- **Start-up harness**: `tools/clistart`, with the `apiuse` census of cobra and pflag
  symbol use.

No start-up speed-up was claimed by v0.1.0; v0.3.0 above has the first measurement.

The [hamadryad repository](https://github.com/go-hamadryad/hamadryad) is where the
code lives. What the overview says about a pre-built command tree is still the
intent of the project; so far the help and usage text and, since v0.18.0, the flag plans are pre-built.
