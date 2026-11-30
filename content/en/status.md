---
title: "Status"
weight: 40
---

# Status: v0.2.0, the flag layer and a first cobra core {#status}

| | |
| --- | --- |
| Library code | `pflag`, a port of spf13/pflag v1.1.0, and `cobra`, a port of spf13/cobra v1.10.2 onto it; the compile-time tree does not exist yet |
| Latest release | [v0.2.0](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.2.0) |
| Module path | `github.com/go-hamadryad/hamadryad` (import `github.com/go-hamadryad/hamadryad/pflag` and `.../cobra`) |
| Licence | BSD-3-Clause, as the fleet's default; the `cobra` files keep their Apache-2.0 headers and `cobra/NOTICE` |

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

No start-up speed-up is claimed: that measurement is still to be taken from CI
baseline runs.

The [hamadryad repository](https://github.com/go-hamadryad/hamadryad) is where the
code lives. What the overview says about a pre-built command tree is still the
intent of the project; this page will say when any of it exists.
