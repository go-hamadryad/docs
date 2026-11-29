---
title: "Why"
weight: 30
---

# Why {#why}

Performance is one of this organisation's mantras. Cobra is functionally great; if
we can do better on performance while keeping its expression language and its
description structures, it is worth it.

## The measurement {#measurement}

The evidence is [go-binfmt/fwimg pull request 41](https://github.com/go-binfmt/fwimg/pull/41),
a measurement study (CI run 46268832402, job `write-ab`, one core, medians of 400
interleaved rounds, two runs, 1 KiB output). Its table reads:

| what | how it is read | µs (run 1 / run 2) |
| --- | --- | ---: |
| a bare cobra root | `cobra-only` minus `bare none` | 40 / 60 |
| the command line of fwimg | `fwimg --version` minus `cobra-only` | 290 / 300 |
| the whole conversion in fwimg | `fwimg disk` minus `fwimg --version` | 70 / 70 |

So the command line of fwimg costs 290 to 300 µs above a bare cobra root, and
`--version` does no I/O: the conversion itself, I/O and verification included, is 70
µs. The same study reports a run of 1910 / 1970 µs for fwimg on ext4, which puts
those 290 to 300 µs at about 15 % of a 1 KiB conversion (our arithmetic from its
table, not a figure it states).

## What is not known {#unknown}

The study says what it did **not** establish: how much of the 290 to 300 µs is flag
and command construction, and how much is the size of the binary (3684 to 6235 KiB,
221 to 271 minor faults). "That is the one lead left." Measuring that split is the
first thing to do here; building the tree at compile time can only win back the
construction part.

## Why it matters {#matters}

The fleet's own tools are many cobra commands started many times a day. A
start-up cost that is small once is paid every time.
