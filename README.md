> [!NOTE]
> Versions before 1.0.0 are pre-release software and may change.

# paperboat-index

paperboatlab's index of [Paperboat](https://github.com/paperboatlab/paperboat) packages. Every Paperboat reads it:
the platform's `indexes.toml` lists it first, with the key its signature is checked against.
Everything listed here is free. The format is described in paperboat's
[docs/technical/packages.rst](https://github.com/paperboatlab/paperboat/blob/main/docs/technical/packages.rst).

## Layout

```
index.toml                         paperboat-index = 1, name, description, [signing] key
packages/<name>/<version>.toml                    one paperboat-package.toml per published version
packages/<name>/<version>/paperboat-package.toml  instead, a version that Paperboat 0.5.0 can't read
packages/<app>/<version>/app.toml                 an app's package only: the app.toml in its release, byte for byte
packages-2/…                                      the same layout, read by Paperboat from 0.15.0 on
SHA256SUMS, SHA256SUMS.sig         written by CI on main: don't edit
```

`packages-2/` is for what an older Paperboat must not see. It is read from 0.15.0 on, beside `packages/`, under the same
signature, and both are one list of versions for each name; Paperboat before 0.15.0 never reads it and says nothing
about it. Apps go there: before 0.14.1, installing an app's package over a copy installed without the index leaves the
old app in place. One name and version is in one of the two folders, never both, and an entry's `paperboat-package`
follows its `paperboat` range: 2 when that asks for Paperboat 0.20.0 or later, else 1. A Paperboat before 0.20.0 passes
over a 2 and takes the newest version with a 1. `check_index.py` refuses both faults.

An entry is a `paperboat-package.toml`: `[package]` (name, version, description, publisher, repo),
`[dependencies]` (`"<package>" = "<version range>"`), and one `[[addon]]` per thing it installs:
`kind` (`toolkit`, `app`, `runtime`, …), `name`, `source` pinned to a commit
(`{ git = "…", tag = "v1.2.0", commit = "<40 hex>" }`) and what it `provides`: a toolkit's blocks, less those Simplicial has built in
(paperboat's CI compares the newest version with `scripts/check_toolkits.py` and fails on a difference).

Paperboat 0.5.0 reads every `.toml` file directly in a package's folder as an entry, and warns on every command
about one it can't read. An entry that uses a key it doesn't know (`plugin`, Paperboat 0.6.0) is therefore
`packages/<name>/<version>/paperboat-package.toml`, a folder 0.5.0 never reads, and Paperboat 0.6.0 reads it from
there (QA of paperboat 0.6.0, NB3: optimization 0.2.3 moved there, byte for byte). A version has one entry.

An app is a package named after it (paperboat 0.6.0, pb#261). Its `app` add-on is the release's archive,
`source = { url = "https://…/<app>-<version>.tar.gz", sha256 = "<64 hex>" }`, which holds one folder
`<app>-<version>` with the app's `app.toml` at its top. Its examples are `example` add-ons from the same archive with
a `subdir`, so one download serves both. The app's `app.toml` is also published beside the entry as
`<version>/app.toml`, in a folder named after the version, and signed with it: Paperboat reads it before the app is
installed (`app list`, a command word's hint, the file types it opens). An entry for an app says
`paperboat = ">=0.6.0"`. An older Paperboat reads only the `.toml` files directly in a package's folder, so it never
sees the folder and says nothing about it (a `<version>.app.toml` beside the entry made 0.5.0 warn on every command,
paperboat QA N11; `check_index.py` refuses one).

The first entries were made from paperboat's `toolkits.toml` by its `scripts/index_from_toolkits.py`; this repository
is the source from now on.

A package leaves only as a whole, and only when `left.toml` says so on a line of its own, with its name, the date and
what to install instead: `<name> = { date = 2026-12-31, instead = "<package>" }`. Its name stays taken: it has no entry
again, and the line stays (`check_index.py`).

## Publishing a version

1. Tag the release in the package's repository.
2. Open a pull request adding `packages/<name>/<version>.toml`, its `source` pinned to that tag and its commit
   (`git ls-remote --tags <repo>`; an annotated tag's `^{}` line is the commit).

For an app, the release's workflow drafts the pull request: the entry, its archive's `sha256`, and its `app.toml`
copied from the release as `packages/<app>/<version>/app.toml`; put both under `packages-2/`.

A published version is never changed or removed: publish a new version instead. Paperboat refuses an entry rewritten
under a version it has already seen.

## CI

`.github/workflows/ci.yml` builds paperboat's CLI at `PAPERBOAT_REF`, a fixed paperboat commit that is bumped
deliberately: that code runs with the signing key. On every pull request and push it runs:

- `scripts/check_index.py`: every pinned source is still what its tag points at, and no entry that exists on the base
  (on `main`, as last signed) changed. `index.toml` may declare `[signing]` only once paperboat's latest release
  records that key, since a Paperboat without the key refuses the index;
- `scripts/check_index.py` on apps and runtimes (paperboat 0.6.0, pb#261): an app's package is named after its app;
  its archive downloads, matches its `sha256` and holds one folder `<app>-<version>` whose `app.toml` is byte for byte
  the `<version>/app.toml` beside the entry. Of each app's newest version, the home port is in 30471–30499 and no other app's,
  and a file type it opens and a command word it adds are no other app's: this index is the referee for its apps. The app's folder in its archive passes `paperboat app check`, run by the CLI this CI builds (`--paperboat`). An
  example from an archive has its `example.toml` there. A runtime add-on's `runtime.toml` pins its image by digest and
  names a signer, and `check_runtime_signers.py` (cosign) finds that digest signed by it;
- `paperboat index add`: it must read every entry with no warning (the check signs a copy with a throwaway key).

On `main` (one run at a time, on main's tip) it then:

1. raises `index.toml`'s `serial` and signs with `scripts/sign_index.py` and the `INDEX_SIGNING_KEY` secret;
2. checks the result as a user's Paperboat would, against the key paperboat's release ships;
3. commits `index.toml`, `SHA256SUMS` and `SHA256SUMS.sig`.

If main moved on in the meantime, the push fails and the newer commit's run signs it. Without the secret it only notes
that the index isn't signed, unless `index.toml` declares `[signing]`: then it fails.

**Turning signing on** goes in this order:

1. The public key goes in paperboat's `indexes.toml`, and a paperboat release ships it.
2. Then `[signing] key = "ssh-ed25519 …"` is added here.

To check locally, from a paperboat checkout: `scripts/check_index.py <this folder> [--base origin/main]`.
