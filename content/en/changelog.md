---
title: "Changelog v0.8 to v0.19.3"
weight: 45
---

# Changelog: v0.8.0 to v0.19.3 {#changelog}

Source: the [release notes](https://github.com/go-hamadryad/hamadryad/releases) of each
tag. Each entry is the release's own title and pull request. **No wall-time speed-up
over upstream cobra is claimed**: the release notes in this range state no start-up
figures before v0.18.0 (whose allocation counts and "not measurable" wall time are in
its row below), and the earlier allocation counts (see [Status](../status/)) are allocations,
not times.

**Upgrading to v0.19.3 from v0.18.0 or later: nothing to rerun.** Up to v0.19.2 the
generated test (`-tags hamadryad`) failed as soon as `go.mod` or `go.sum` had changed, so
every dependency bump asked for a new `hamadryad gen`. Since v0.19.3 it fails only when
the tables differ from what your program renders, and then says to rerun `hamadryad gen`.

**The v0.19.1, v0.19.2 and v0.19.3 fixes are on the import-path route only.** The drop-in modules
used with `replace` were last tagged at v0.7.0 and do not contain them.

**Upgrading to v0.18.0: rerun `hamadryad gen`.** Below v1 a breaking change is a MINOR
release. The generated tables now hold flag plans and the generated test compares them
with the live command tree, so it fails until you regenerate. A binary whose tables hold
no `Plans` behaves exactly as before. The pre-built tables have been on by default since
v0.17.0 on the import-path route (the drop-in route still needs `-tags hamadryad`); the opt-out is `-tags hamadryad_notables`, and the plans follow the same build
constraint.

| Release | Change |
| --- | --- |
| [v0.19.3](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.19.3) | `cobra/gen`: the generated test no longer fails on a dependency bump that leaves the tables right. It still fails on a changed help or usage text, a new or missing command, a new flag or a table of another format. No API change, and nothing changes at run time ([#66](https://github.com/go-hamadryad/hamadryad/pull/66)) |
| [v0.19.2](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.19.2) | `cobra`: in a command tree that uses a normalize function (`SetGlobalNormalizationFunc`, or `SetNormalizeFunc` on a command's flags), the persistent flags a command inherits could end up under other names than upstream's; such trees now start by the longer path upstream takes, and the others are not affected. No API change. Start-up of programs without a normalize function against v0.19.1 is "not measurable", but 9 of the 12 readings are slower, by up to 6.1 µs out of about 0.9 ms, so a cost of a few microseconds is possible; the cost for programs that use one was not measured. Still different from upstream in rare cases: what `Visit` and `NFlag` report when a normalize function brings two flags to one name ([#65](https://github.com/go-hamadryad/hamadryad/pull/65)) |
| [v0.19.1](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.19.1) | `pflag`: when two flag sets share a flag (`AddFlagSet`) and one of them renames it with a normalize function, the other set keeps the name it registered, as upstream does; before, it answered to the new name instead. The faulty code dates from the first `pflag` core. No API change. Start-up against v0.19.0 is "not measurable", but `fwimg --help` reads 3 to 7 µs slower in all three copies (noise floor 5.3 µs, out of about 930 µs) ([#64](https://github.com/go-hamadryad/hamadryad/pull/64)) |
| [v0.19.0](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.19.0) | `gen`: warns on stderr when the tables of a default-route CLI stay opt-in and records why in the file's header, with no machine path; a test covers the tagless default route ([#62](https://github.com/go-hamadryad/hamadryad/pull/62)) |
| [v0.18.0](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.18.0) | Flag plans, slices S1/S2 of the compile-time tree ([#56](https://github.com/go-hamadryad/hamadryad/pull/56)). **Breaking MINOR: rerun `hamadryad gen`.** On the fwimg pilot the `RootCmd` build goes from 111 to 98 allocations and `--help` from 198 to 185. No wall-time verdict: "not measurable" (A/A floor 13.9 and 14.3 µs, about 1.4 %; a few single copies read +1.5 to 1.9 % slower, never all three together) |
| [v0.17.0](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.17.0) | `gen`: pre-built tables on by default on the default route; `-tags hamadryad_notables` switches them off ([#54](https://github.com/go-hamadryad/hamadryad/pull/54)); README updates ([#52](https://github.com/go-hamadryad/hamadryad/pull/52), [#53](https://github.com/go-hamadryad/hamadryad/pull/53)) |
| [v0.16.3](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.16.3) | `shellwords`: `TestLinear` asserts a growth ratio, not a wall-clock bound ([#51](https://github.com/go-hamadryad/hamadryad/pull/51)) |
| [v0.16.2](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.16.2) | `hamadryad gen`: a refusal names the object that refused ([#50](https://github.com/go-hamadryad/hamadryad/pull/50)); reviewed by 2 adversarial AI agents, all comments posted from the same GitHub account, so their independence is attested by the per-agent comments, not proven by identity |
| [v0.16.1](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.16.1) | `hamadryad gen`: a module-wide lock so two packages of one module take turns ([#49](https://github.com/go-hamadryad/hamadryad/pull/49)) |
| [v0.16.0](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.16.0) | `hamadryad gen`: SIGTERM the process group before SIGKILL; a Job Object on Windows ([#48](https://github.com/go-hamadryad/hamadryad/pull/48)) |
| [v0.15.1](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.15.1) | `gen` comment, README and help-text tidy ([#46](https://github.com/go-hamadryad/hamadryad/pull/46)); four LOW review findings cleared ([#47](https://github.com/go-hamadryad/hamadryad/pull/47)) |
| [v0.15.0](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.15.0) | `gen` always takes the cache-file lock with the directory `flock`; the Windows 128-bit id falls back only on "unsupported" ([#45](https://github.com/go-hamadryad/hamadryad/pull/45)) |
| [v0.14.0](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.14.0) | `gen` keeps the lock file out of the package directory ([#44](https://github.com/go-hamadryad/hamadryad/pull/44)) |
| [v0.13.0](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.13.0) | `flagtypes`: `Union` follow-ups, a wrapped `Skip` fails closed, the form name once ([#42](https://github.com/go-hamadryad/hamadryad/pull/42)) |
| [v0.12.0](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.12.0) | New package `flagtypes`: enum and union flag values for pflag and cobra ([#40](https://github.com/go-hamadryad/hamadryad/pull/40)) |
| [v0.11.0](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.11.0) | `hamadryad gen` kills the whole process tree on interrupt and locks with the kernel ([#43](https://github.com/go-hamadryad/hamadryad/pull/43)) |
| [v0.10.0](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.10.0) | New package `shellwords`: a POSIX word splitter for cobra's `SetArgs` ([#39](https://github.com/go-hamadryad/hamadryad/pull/39)) |
| [v0.9.0](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.9.0) | `cobra` drops its package-level regexp ([#41](https://github.com/go-hamadryad/hamadryad/pull/41)) |
| [v0.8.0](https://github.com/go-hamadryad/hamadryad/releases/tag/v0.8.0) | `hamadryad gen` generates for the cobra the CLI actually imports ([#38](https://github.com/go-hamadryad/hamadryad/pull/38)) |

The behaviour of `gen` locking and of `shellwords` and `flagtypes` is described in the
[repository README](https://github.com/go-hamadryad/hamadryad#readme).
