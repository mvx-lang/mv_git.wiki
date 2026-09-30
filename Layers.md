# Layers: how the verb and the command line are built

There are two ways into mv_git, and they are built differently on purpose.

- **The verb** — `GIT ...` typed at TCL, or called from BASIC. You are already
  inside an MV session.
- **The command line** — `mvx-git`, `udt-git`, `uv-git`, `jb-git`. You are not
  inside anything; the tool has to reach the MV system from outside.

Both drive **the same engine**. What differs is how records are reached and
where the git-object work happens — and the reason it differs is licensing.

---

## The short version

> **The record work always happens in the session that is already paid for.
> Only the git-object work is allowed to leave it, and only where the platform
> gives it no choice.**

That single rule explains every box in every diagram below.

---

## One engine, four record backends

`src/mvxgit.c` is the whole engine: reading and writing hash-file records
straight to and from git objects, with the live records as the working tree.
It speaks a narrow record API — `mv_open`, `mv_read`, `mv_write`,
`mv_select`, `mv_readnext`, `mv_createfile`, `mv_filelist`, the value type
`mv_value`, and a handful more.

Those names are bound **at compile time**, one binary per platform
(`src/mvxgit.h`):

| build flag | records come from | file |
|---|---|---|
| *(default)* | the MVX runtime, libmvxrt | `mvx_runtime.h` |
| `MVXGIT_MVXC` | the MVX **client library**, libmvxc — what `mvx-git` is built with | `mvxcgit_rt.c` |
| `MVXGIT_UDT` | UniData's InterCall API | `udtgit_rt.c` |
| `MVXGIT_JBASE` | jBASE's `Jedi*` API | `jbasegit_rt.c` |
| `MVXGIT_GITD` | a session running `BP/GIT.AGENT`, over a pipe | `agent_rt.c` |

No runtime indirection, no vtable: the same engine source, 659 call sites, and
only the record layer differs. Each non-MVX backend defines its own `mv_value`
(a plain owned byte buffer), so the engine never depends on any one platform's
value internals.

---

## The verb: stay in the session you are already in

```
        TCL:  GIT COMMIT -m "..."
                    |
              BP/GIT  (BASIC, the cmd framework)
                    |
        ------------+------------------------------------------
        MVX         UniData            UniVerse        jBASE
        |           |                  |               |
   libmvxgit   BASIC drives the   BASIC drives the   jbasecallc
   in-session  record loop        record loop        (DEFC)
   (sub ABI)   +                  +                  in-process
               gitcallcb.c        mvgitd  <-- the ONLY
               (CallC, libgit2)   (framed protocol)   one that
               in-process         background process  leaves
```

On every platform the **records are read and written by the session the user is
already sitting in**. What varies is only where libgit2 runs:

- **MVX** — the engine is a library the session loads; git objects and records
  are both in-process.
- **UniData** — `gitcallcb.c` is CallC, loaded into the session. Its own header
  states the rule: *"the UniBasic GIT verb drives the record loop on the CURRENT
  session (no InterCall, no second licence) and calls these only for the libgit2
  work; C never calls back into BASIC."*
- **jBASE** — `jbasecallc.c`, a DEFC entry point, same shape.
- **UniVerse** — the git-object work goes to **`mvgitd`**, a background process
  that has **no record layer at all** (`gitd_rt.c`: the record primitives abort
  if ever reached). The records never leave the session; only git objects cross
  the boundary.

  **Not because UniVerse lacks a CallC equivalent — it has one.** GCI, the
  General Calling Interface: declarations in `$UVHOME/GCI`, C in
  `$UVHOME/gcidir`, built into `$UVHOME/bin/libu2gci.so`. It works on a *trial*
  licence, as an unprivileged user, in an ordinary account, with no rebuild —
  measured, not assumed:

  ```
  DECLARE GCI getpid
  A = getpid()          → 1857395
  ```

  A **function** call, not `CALL` — `CALL getpid(PID)` compiles clean and then
  fails at run time looking for a BASIC subroutine. The shipped example is
  `$UVHOME/BP/GETLOCALTIME`, which does `DECLARE GCI GetLocalTime` then
  `status = GetLocalTime(...)`. None of the GCI *administration* (`CATALOG.GCI`,
  the `GCI` and `DATA.TYPES` VOC pointers) is needed to call a function already
  in the library.

  **The obstacle is adding your own C.** The functions live in one library per
  installation, owned by the DBA account and built from the vendor's own
  `gcidir`, so shipping libgit2 into it means root, a compiler, and rebuilding a
  vendor library alongside its own objects — on a customer's licensed install.
  `gci.install`, `gci.delete` and `gci.menu.u` are root-only scripts. And
  `gci.h` redefines `malloc`/`free` to `u2malloc`/`u2free`, so anything linked in
  allocates through UniVerse: a library calling plain `malloc` internally mixes
  allocators, and that fails at run time rather than at build time.

  A background process avoids all of it, and *a session is a licence* argued for
  one independently. Not established either way: whether a package can register
  a **separate** library rather than extending the vendor's. That is the
  question to settle before reopening this.

`BP/GIT` says this itself, before it does anything:

> Off MVX the git objects live outside this session — CallC on UniData, the
> background process on UniVerse — and both fail silently when absent, so probe
> once and fail with that platform's own remedy.

---

## The command line: there is no session yet, so make exactly one

```
      $ udt-git commit -m "..."
                    |
            mvconn  (the connection object — mvconn.h)
                    |
        ------------+------------------------------------------
        MVX         jBASE              UniData / UniVerse
        |           |                  |
   libmvxc, the    direct C into    mvsession: start ONE session
   client library  Jedi*            running BP/GIT.AGENT and talk
                   (session object  to it over a pipe
                   factory)         (agent_rt.c + mvsession.c)
```

- **MVX and jBASE** can make a connection from C directly. On MVX that is the
  **`libmvxc` client library** — the same contract `mv-connect` and any language
  binding uses, so `mvx-git` is not a special case with privileged access to the
  runtime's internals; it links `libmvxc` alone and references no `mvx_*` symbol
  (mvx-lang/mv_git#267). jBASE uses `JBASESessionObjectFactory()`. OpenQM will
  join this column.
- **UniData and UniVerse** cannot: their record APIs either need a session or
  are not reachable from an outside process at all. So the CLI starts one — a
  single session running `BP/GIT.AGENT` — and speaks to it over a pipe.

### A session is a licence

That is the constraint `mvsession` is shaped around, and it is why the U2 side
is not simply "fork a session whenever you need a record":

- one session per account, opened only when there is work in it;
- a cap on how many may be open at once, **defaulting to 1** — `mvs_open()`
  closes the least recently used rather than exceed it, so the cap is a
  guarantee and not a hint;
- an idle window (30s), because a session nobody is using should not keep
  costing a licence — but reconnecting is not free either;
- closed by asking it to `QUIT` and waiting, escalating to a signal only if it
  will not go, because **a session that dies abruptly can leave its licence
  held**;
- `mvs_close_all()` on SIGINT/SIGTERM, so an interrupted run strands nothing.

---

## Why the verb does not just call the command line

It is the obvious simplification — one implementation, the verb shells out —
and it is wrong for one reason:

**it would cost a second licence, every time.**

A user typing `GIT COMMIT` at TCL is already occupying a session. On UniData or
UniVerse, spawning `udt-git`/`uv-git` from inside it would have that process
start *another* session to reach the records — so a single commit would hold two
licences at once, and a site with N users doing version control would need 2N.
On a licensed-by-session platform that is not a detail, it is the difference
between the tool being usable and not.

There are two further reasons, both real but secondary:

- **It would be the wrong session.** The CLI's session is a *different* session
  from the user's: different select list, different locks, different open files.
  A commit driven from outside cannot see uncommitted work the user's own
  session is holding.
- **UniData's CallC gives C no file API.** Even in-process, C cannot read records
  on UniData — which is why the verb there is "BASIC drives the records, C does
  the git" (Model B) rather than "C does everything".

So the two paths stay separate, and the thing they share is the engine, not the
process.

---

## The same protocol, both ways round

The U2 platforms end up with a pipe in both directions, and it is deliberately
the *same* framed hex protocol (`src/gitproto.h`) with the roles swapped:

| | client | server | carries |
|---|---|---|---|
| **verb**, UniVerse | BASIC, in the user's session | `mvgitd` | git-object work |
| **command line**, UniData & UniVerse | the C driver | a session running `BP/GIT.AGENT` | record work |

One framing, one set of bugs to fix, and each side is a server in one direction
and a client in the other.

---

## Where the pieces live

| file | what it is |
|---|---|
| `src/mvxgit.c` | the engine — records to and from git objects |
| `src/mvxgit.h` | the record seam: which backend this binary was built with |
| `src/mvconn.h`, `src/mvconn.c` | the CLI's connection object |
| `src/mvsession.h`, `src/mvsession.c` | one MV session over a pipe, and the licence discipline |
| `src/agent_rt.c` | records over that session (the `MVXGIT_GITD` backend) |
| `src/udtgit_rt.c`, `src/jbasegit_rt.c` | records over InterCall / `Jedi*` |
| `src/gitd.c`, `src/gitd_rt.c` | `mvgitd` — git objects for a session that keeps its own records |
| `src/gitcallcb.c`, `src/jbasecallc.c` | the in-session verb's C half |
| `BP/GIT`, `BP/GIT.*` | the verb itself |
| `BP/GIT.AGENT` | the account I/O agent the CLI drives on the U2s |
