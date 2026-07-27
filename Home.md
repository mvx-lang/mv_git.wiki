# mv_git — record-git for MultiValue

**mv_git** is the record-git engine: git for a MultiValue account, where the
account's hash-file records are read and written directly to/from git objects in
the account's own `.git`, so the working tree *is* the live records (no export
copy). It is a git drop-in that additionally understands MV accounts.

The same engine is compiled per platform:

- **mvx-git** — the build for [MVX](https://github.com/mvx-lang/mvx). MVX
  consumes mv_git as a submodule at `packages/git` and builds `mvx-git` as part
  of its system build.
- **udt-git** — the build for Rocket **UniData** (in progress). Same commands,
  same git history; records read through UniData's own file I/O.

## Open account format

An account is exchanged between platforms in a backend-neutral **open account
format**, opt-in via the git config flag `mvx.openaccount` (the `core.autocrlf`
analogue):

- the committed working tree *is* the open form (legible records + dictionaries);
- `.DICT/%FILE%` carries just the portable class `DIR` or `hash`;
- `VOC`/`MD` hold portable `F` file pointers;
- the account descriptor is `.mv-account` (converted `.mvx` ↔ `.mv-account`);
  UniData has no on-disk descriptor, so udt-git reads it transiently.

So a clone/checkout by one build rebuilds into a live account on the other.

## Building

As an MVX submodule the build is driven by MVX's `mkpkg.sh`. Standalone, point
it at a built MVX source tree:

```sh
MVX_ROOT=/path/to/mvx-lang ./build-native.sh
```

## Source layout

`src/mvxgit.c` — the engine; `src/mvx-git.c` — the CLI; `BP/`, `VOC/`, `PKG` —
the MVX package (the `GIT` verb and subroutines).
