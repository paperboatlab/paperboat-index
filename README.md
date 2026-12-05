# paperboat-index

paperboatlab's index of [Paperboat](https://github.com/paperboatlab/paperboat) packages. Every Paperboat reads it:
the platform's `indexes.toml` lists it first, with the key its signature is checked against.
Everything listed here is free. The format is described in paperboat's
[docs/technical/packages.rst](https://github.com/paperboatlab/paperboat/blob/main/docs/technical/packages.rst).

## Layout

```
index.toml                         paperboat-index = 1, name, description, [signing] key
packages/<name>/<version>.toml     one paperboat-package.toml per published version
SHA256SUMS, SHA256SUMS.sig         written by CI on main: don't edit
```

An entry is a `paperboat-package.toml`: `[package]` (name, version, description, publisher, repo),
`[dependencies]` (`"<package>" = "<version range>"`), and one `[[addon]]` per thing it installs:
`kind` (`toolkit`, `app`, `runtime`, …), `name`, `source` pinned to a commit
(`{ git = "…", tag = "v1.2.0", commit = "<40 hex>" }`) and what it `provides`.

The first entries were made from paperboat's `toolkits.toml` by its `scripts/index_from_toolkits.py`; this repository
is the source from now on.

## Publishing a version

1. Tag the release in the package's repository.
2. Open a pull request adding `packages/<name>/<version>.toml`, its `source` pinned to that tag and its commit
   (`git ls-remote --tags <repo>`; an annotated tag's `^{}` line is the commit).

A published version is never changed or removed: publish a new version instead. Paperboat refuses an entry rewritten
under a version it has already seen.

## CI

`.github/workflows/ci.yml` builds paperboat's CLI at `PAPERBOAT_REF`, a fixed paperboat commit that is bumped
deliberately: that code runs with the signing key. On every pull request and push it runs:

- `scripts/check_index.py`: every pinned source is still what its tag points at, and no entry that exists on the base
  (on `main`, as last signed) changed. `index.toml` may declare `[signing]` only once paperboat's latest release
  records that key, since a Paperboat without the key refuses the index;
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
