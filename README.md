# docs

Documentation of [go-hamadryad](https://github.com/go-hamadryad), built with Hugo
and the [tannevaled/hextra](https://github.com/tannevaled/hextra) fork (a submodule
pinned at the release tag `v0.24.1`, the latest release read on 2026-11-29).

Published at <https://go-hamadryad.github.io/docs/>: the overview, where the name
comes from, why the library is planned and the measurement behind it, and its
status (v0.1.0: the pflag flag layer; the cobra core does not exist yet).

```sh
git clone --recurse-submodules https://github.com/go-hamadryad/docs
hugo server
```

Build as CI does: `hugo --gc --minify --panicOnWarning --printPathWarnings`.
