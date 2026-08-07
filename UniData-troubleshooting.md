# UniData troubleshooting — deploying `udt-git`

The [UniData demo](udt-demo) shows the setup on a correctly-configured server.
This page is the flip side: **symptoms you may hit and how to fix them**, mostly
around UniObjects/UniRPC, which a stock install (or a Trial Edition) does not
always leave ready.

**First step for any of these:** run the release's preflight, which checks the
whole runtime in one shot:

```console
$ UDTHOME=/usr/ud83 sh preflight.sh
```

---

## `cannot open UniData session … (code 81014)`

**Meaning.** `81014 = UVRPC_CANT_FIND_SERVICE` — unirpcd could not find the
`udcs` service in its services file. Every `udt-git` record operation
(`add`, `commit`/`status` that read records) fails; `init` still "works" because
it only touches the local git side.

> **Don't assume the service is missing.** `udtsetup` **does** configure `udcs`
> (and `defcs`, `udserver`, …) at install time. But `unirpcservices` is owned
> `root:bin`, mode **600** — reading it as a non-root user returns *nothing*
> (permission denied), which is easy to mistake for an empty/missing config.
> **Check it with `sudo`** before touching it:
>
> ```console
> $ sudo cat /usr/unishared/unirpc/unirpcservices
> udcs /usr/ud83/bin/udapi_server * TCP/IP 0 3600
> defcs /usr/ud83/bin/udapi_server * TCP/IP 0 3600
> ...
> ```
>
> Overwriting a correctly-configured file (because a non-root `cat` looked
> empty) is itself a common way to *cause* 81014.

**If the entry really is missing or malformed**, the format is exact —
`service program host transport flag timeout`:

```
udcs   /usr/ud83/bin/udapi_server * TCP/IP 0 3600
defcs  /usr/ud83/bin/udapi_server * TCP/IP 0 3600
```

A frequent mistake is a stray field after the name, e.g.
`udcs 0 /usr/ud83/bin/udapi_server` — unirpcd silently fails to parse that line
and every session open returns 81014. **unirpcd only reads the file at
startup**, so restart it after any edit:

```console
$ export UDTHOME=/usr/ud83 PATH=$UDTHOME/bin:$PATH
$ sudo -E stopunirpcd ; sudo -E startunirpcd
```

## `add` succeeds to connect but every login is rejected — fresh/cloud installs

Even with `udcs` configured, a *newly provisioned* server (especially a cloud
image) is usually missing two things UniObjects login needs:

- **`/etc/pam.d/udcs`** — `udtsetup` does not create it, and without it PAM
  falls through to deny, so the login fails. Create it:

  ```console
  $ printf 'auth     required pam_unix.so nullok\naccount  required pam_unix.so\n' \
      | sudo tee /etc/pam.d/udcs
  ```

- **A password on the login user** — cloud images create the user **key-only**
  (`passwd -S` shows `LK`, password locked), so there is nothing for
  `UDT_PASSWORD` to authenticate against. Give it one (matching `UDT_PASSWORD`).

---

## `udtsetup` (or any udt binary): `libunidata.so: cannot open shared object file`

**Cause.** UniData's own shared libraries (`libunidata.so`, `libu2callc.so`, …)
live in `$UDTHOME/bin`, which is not on the dynamic loader's path. Even
`udtsetup`'s helper `accessory` needs them, so a fresh install can loop on the
license prompt printing this error.

**Fix — put `$UDTHOME/bin` on the loader path once:**

```console
$ echo /usr/ud83/bin | sudo tee /etc/ld.so.conf.d/unidata.conf
$ sudo ldconfig
```

---

## The session connects but the login is rejected

**Cause.** No PAM service for the connection service, so authentication falls
through to `pam_deny`; or the login user has no password.

**Fix.**

```console
$ printf 'auth     required pam_unix.so nullok\naccount  required pam_unix.so\n' \
    | sudo tee /etc/pam.d/udcs
# and give UDT_USER a real password that matches UDT_PASSWORD
```

Cloud images often create the login user **key-only** (no password) — set one,
or the UniObjects login has nothing to authenticate against.

---

## `udt-git add` reports `staged 0 record(s)`, `status` shows nothing

The session opened fine, but the target has no records to stage.

- The `-a <account>` directory must be a **real UniData account** UniData can
  `LOGTO` — a valid `VOC` with file pointers that resolve *inside that
  directory*. Copying another account's `VOC` (e.g. `XDEMO`'s) does **not** make
  a working account; use the bundled **`demo`** account, or create one properly.
- The named file must actually contain records — check in a session:
  `COUNT <FILE>`.

---

## `libgit2` missing or wrong version

**Version required.** The `udt-git` release binary dynamically links
**`libgit2.so.1.9`** — i.e. libgit2 **1.9.x**. libgit2's soname is
`major.minor`, so a different series (1.8, 1.10, or the ancient 0.26) will
**not** load, even though the file is called `libgit2.so`. Check what the binary
actually needs with `ldd ./udt-git | grep libgit2`.

- **Runtime (prebuilt release):** libgit2 **1.9.x**.
- **Minimum to build from source:** libgit2 **≥ 1.0.0** (the engine uses
  `git_blob_create_from_buffer`, added in 1.0). The binary you build then needs
  whatever series you built it against — so build against 1.9.x to match the
  released binaries.

**Distros ship far older.** Rocky/RHEL 8 base only has **0.26.8**
(`libgit2.so.26`). **EPEL 8** carries a newer versioned compat package,
**`libgit2_1.7` = 1.7.2** (`dnf install epel-release && dnf install
libgit2_1.7`, giving `libgit2.so.1.7`) — but that is **1.7, not 1.9**, so it
does *not* satisfy a release binary linked against `.so.1.9`. No 1.8/1.9 is
packaged for EL8 anywhere.

> **Tip.** If you build `udt-git` yourself, building it against EPEL's
> `libgit2_1.7-devel` instead of a hand-built 1.9 means the binary needs only
> `libgit2.so.1.7`, which end users can then get from EPEL with a single
> `dnf install libgit2_1.7` — no source build on their side. The engine's floor
> is 1.0, so 1.7 is fine.

To match the **official 1.9.x** release binaries, build 1.9.x from source:

```console
$ sudo dnf install -y gcc make cmake git openssl-devel zlib-devel
$ git clone --depth 1 -b v1.9.1 https://github.com/libgit2/libgit2
$ cmake -S libgit2 -B libgit2/b -DCMAKE_INSTALL_PREFIX=/usr/local \
        -DCMAKE_INSTALL_LIBDIR=lib64 -DBUILD_TESTS=OFF -DUSE_SSH=OFF
$ cmake --build libgit2/b -j2 && sudo cmake --install libgit2/b
$ echo /usr/local/lib64 | sudo tee /etc/ld.so.conf.d/local.conf && sudo ldconfig
```

Then re-run `sh preflight.sh` until the libgit2 line is `ok`.

---

## UniRPC session error codes (`81xxx`)

From `$UDTHOME/bin/include/intcall.h` — the code `udt-git` prints on a failed
session open:

| Code  | Name                     | Meaning / fix |
|-------|--------------------------|---------------|
| 81011 | `UVRPC_UNKNOWN_HOST`     | bad `UDT_HOST`, or the host isn't responding |
| 81012 | `UVRPC_FORK_FAILED`      | unirpcd couldn't fork the service — check the service's program path + perms |
| 81013 | `UVRPC_CANT_OPEN_SERV_FILE` | `unirpcservices` missing/unreadable (wrong path or permissions) |
| 81014 | `UVRPC_CANT_FIND_SERVICE`| the `udcs` service isn't in `unirpcservices` (or is malformed) — see above |
| 81015 | `UVRPC_TIMEOUT`          | connection timed out |
| 81016 | `UVRPC_REFUSED`         | `unirpcd` isn't running — `startunirpcd` (or `startud`) |
| 81018 | `UVRPC_SERVICE_PAUSED`   | the service is paused on the server |
| 81019 | `UVRPC_BAD_TRANSPORT`    | invalid transport — check the `TCP/IP` field in the service line |
| 81030 | `UVRPC_SSL_NOT_SUPPORTED`| the client asked for SSL the server doesn't offer |
