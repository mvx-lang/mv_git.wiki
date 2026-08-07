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

`udt-git` is built against **libgit2 1.9.x**; distributions ship a much older
one, so the release binary won't resolve it. Build 1.9.x from source into
`/usr/local` (see the [demo](udt-demo)), then `sudo ldconfig`, and re-run
`sh preflight.sh` until the libgit2 line is `ok`.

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
