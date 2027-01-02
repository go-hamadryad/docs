---
title: "Overview"
weight: 10
---

# go-hamadryad documentation {#go-hamadryad}

**hamadryad** is planned as a drop-in, API-compatible substitute for
[spf13/cobra](https://github.com/spf13/cobra). Its command tree (commands, flags,
defaults, and the help, usage and completion text) is **built at compile time** into
static tables, so start-up builds nothing. Your existing code (`RootCmd()`,
`AddCommand`, `Flags().XxxVarP`, tests driven with `SetArgs`, `SetOut` and `SetErr`)
stays as it is: only the module is substituted, by a `go.mod` `replace` or by our
import path. Building the tree at run time remains only as the fallback for what
cannot be built ahead of time.

> **Status: the latest release is v0.19.3.** `pflag`, a port of spf13/pflag
> v1.1.0, and `cobra`, a port of spf13/cobra v1.10.2, exist; the full compile-time
> tree does not (v0.18.0 adds its first slices, S1/S2, generated flag plans). The rest of this page describes the intent. See
> [Status]({{< relref "status.md" >}}) for what v0.19.3 contains, and the
> [changelog]({{< relref "changelog.md" >}}) for the upgrade notes.

## Pages {#pages}

| Page | What it says |
| --- | --- |
| [The name]({{< relref "name.md" >}}) | why a king cobra and a tree-bound nymph, with the sources |
| [Why]({{< relref "why.md" >}}) | the motivation, and the measurement it starts from |
| [Design choices]({{< relref "design-choices.md" >}}) | why each design choice was made: the measured ceiling and the comparison table |
| [Status]({{< relref "status.md" >}}) | what exists, and what does not |

## Repositories {#repositories}

- [hamadryad](https://github.com/go-hamadryad/hamadryad): the library (v0.19.3: `pflag`, `cobra`, `hamadryad gen`).
- [brand](https://github.com/go-hamadryad/brand): the logo in every format.
- [.github](https://github.com/go-hamadryad/.github): the organisation profile.
- [go-hamadryad.github.io](https://github.com/go-hamadryad/go-hamadryad.github.io): the [landing page](https://go-hamadryad.github.io/).
- [docs](https://github.com/go-hamadryad/docs): this site.
