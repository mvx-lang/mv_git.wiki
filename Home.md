# mv_git — record-git for MultiValue

**mv_git** puts a MultiValue account under real version control. It is git for
hash-file records: the account's own records, dictionaries and VOC are read and
written directly to and from git objects in the account's `.git`, so **the live
account is the working tree**. There is no export copy to keep in step.

Current release: **2.1.0** — see [the release notes][rel] for everything since
1.6.1.

[rel]: https://github.com/mvx-lang/mv_git/releases/latest

## Two ways to drive it

Every platform gives you both, and since 2.0.0 **they commit identical bytes**,
so it does not matter which one made a commit:

| | |
| --- | --- |
| **In a session** | `GIT STATUS`, `GIT ADD -A`, `GIT COMMIT -m "..."` — a verb, cataloged in the account |
| **From the shell** | `udt-git status`, `uv-git add -A`, `mvx-git commit -m "..."` — a drop-in for `git` |

The CLIs take the same subcommands, flags and argument order as stock git, so
existing habits and scripts carry over.

## Platforms

| Platform | CLI | Install guide | State |
| --- | --- | --- | --- |
| **Rocket UniData** | `udt-git` | [Installing on UniData](Installing-on-UniData) | Supported |
| **Rocket UniVerse** | `uv-git` | [Installing on UniVerse](Installing-on-UniVerse) | Supported |
| **[MVX](https://github.com/mvx-lang/mvx)** | `mvx-git` | [Installing on MVX](Installing-on-MVX) | Supported |
| **jBASE** | `jb-git` | — | Supported, since 2.1.0 |
| **OpenQM / [ScarletDME](https://github.com/geneb/ScarletDME)** | `qm-git` | — | In development ([#243](https://github.com/mvx-lang/mv_git/issues/243)) — see below |

The same engine is compiled for each; only the record layer differs.

### OpenQM — ported, waiting on upstream

The OpenQM port lives on the
[`243-openqm-port`](https://github.com/mvx-lang/mv_git/tree/243-openqm-port)
branch — `qm-git`, the QMClient record arm, the `CCALL` half, and the `qm/`
install glue. **It is not released yet**, because four fixes it depends on are
still open upstream:

| PR | what it fixes |
|---|---|
| [ScarletDME#107](https://github.com/geneb/ScarletDME/pull/107) | the shipped `docker/Dockerfile` does not build at all — so there is no reproducible instance to build or test against |
| [ScarletDME#109](https://github.com/geneb/ScarletDME/pull/109) | link `qm` with `-rdynamic`; without it a `CCALL`'d library cannot resolve `dh_open` and `dlopen` simply returns NULL |
| [ScarletDME#111](https://github.com/geneb/ScarletDME/pull/111) | `CCALL` truncated every pointer argument to 32 bits on a 64-bit build — passing a buffer faulted the process |
| [ScarletDME#113](https://github.com/geneb/ScarletDME/pull/113) | `CCALL` sized string 2's allocation from string 1, overflowing the heap |

The last three are what the **in-session `GIT` verb** needs: it reaches records
through `CCALL` into QM's own `dh_` layer, which is binary-clean and direct.
The `qm-git` **command line** takes the other route, QMClient, which works on
stock ScarletDME today — but QMClient's `QMWrite` takes no length and truncates
a record at its first NUL, so it needs an encoding for binary content that the
`CCALL` path does not.

mv_git ships the command line and the in-session verb together, never the
command line alone, so the OpenQM release waits for those PRs. The
investigation behind all of this, including the measurements, is on
[#243](https://github.com/mvx-lang/mv_git/issues/243).

## Where to go next

- **[Installing on UniData](Installing-on-UniData)** · **[UniVerse](Installing-on-UniVerse)** · **[MVX](Installing-on-MVX)**
- **[Command reference](Command-reference)** — all 24 commands, verb and CLI
- **[Git structure of an account](Account-git-structure)** — what a commit actually contains
- **[UniData demo walkthrough](udt-demo)** — a captured end-to-end session
- **[UniData troubleshooting](UniData-troubleshooting)**

## Try it without installing anything into your own data

There is a demo account built for exactly this — clone it, break it, throw it
away:

```console
$ udt-git clone https://github.com/mvx-lang/demo.git mydemo
```

A fresh clone reads clean (`status` reports nothing) through both the CLI and the
verb. If yours does not, that is a bug worth reporting.

## Open account format

An account is exchanged between platforms in a backend-neutral **open account
format**, opt-in per repository via `mvx.openaccount` — the `core.autocrlf`
analogue. A UniData account committed in the open form rebuilds as a live
UniVerse or MVX account, and vice versa. See
[Git structure of an account](Account-git-structure).

## Licence and source

GPL-2.0-only. Source, releases and issues:
[github.com/mvx-lang/mv_git](https://github.com/mvx-lang/mv_git).
