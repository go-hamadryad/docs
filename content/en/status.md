---
title: "Status"
weight: 40
---

# Status: v0.1.0, the flag layer {#status}

| | |
| --- | --- |
| Library code | `pflag`, a port of spf13/pflag v1.1.0; the cobra core does not exist yet |
| Latest release | [v0.1.1](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.1.1) |
| Module path | `github.com/go-hamadryad/hamadryad` (import `github.com/go-hamadryad/hamadryad/pflag`) |
| Licence | BSD-3-Clause, as the fleet's default |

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
