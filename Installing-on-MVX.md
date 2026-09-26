# Installing on MVX

On [MVX](https://github.com/mvx-lang/mvx), mv_git is a package of the MVX system
itself: the `GIT` verb plus `mvx-git`, the shell CLI.

## From a release

Take the `mvx` tarball from the
[latest release](https://github.com/mvx-lang/mv_git/releases/latest) — it holds
the compiled verbs, the libgit2 extension library and the `mvx-git` CLI, built
against a published MVX toolchain and locked to os/arch/endianness.

## From source, as an MVX submodule

MVX consumes mv_git as a submodule at `packages/git`, and the build is driven by
MVX's `mkpkg.sh`, which runs `build-native.sh` after cleaning `LIB/`.

Standalone against a **built** MVX source tree:

```console
$ MVX_ROOT=/path/to/mvx-lang ./build-native.sh
```

`build-native.sh` needs `libgit2` and the MVX toolchain: the **client library**
`libmvxc` and its header `mvxc.h`, which is what `mvx-git` links now. An
installed toolchain has both under `$MVXHOME` (`include/` and `lib/`); a source
tree splits them, so it also needs `$MVX_ROOT/client/include` and
`$MVX_ROOT/build` alongside the runtime's own `runtime/include` and
`build/lib`.

Runtime symbols (`mv_*`, `mvx_*`) resolve from the host program at load, exactly
as the storage drivers do; libgit2 links into this one library.

## Using it

Both surfaces work the same as elsewhere:

```console
$ mvx-git init
$ mvx-git add -A
$ mvx-git commit -m "first"
```

```
:GIT STATUS
```

## Plain-git checkouts

Because `.git` is an ordinary repository, any git client can clone the history —
but a plain checkout gives you files, not a live account. `mvx-git-adopt` turns
such a checkout into a live account.

## See also

- [Command reference](Command-reference)
- [Git structure of an account](Account-git-structure)
