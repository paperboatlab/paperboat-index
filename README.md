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

`.github/workflows/ci.yml` builds paperboat's CLI from its `main` and, on every pull request and push:

- `scripts/check_index.py`: every pinned source is still what its tag points at, and no entry that exists on the base
  changed;
- `paperboat index add` reads every entry with no warning (signed with a throwaway key for the check).

On `main` it then signs the index with `scripts/sign_index.py` (`ssh-keygen -Y sign -n paperboat-index`) and the
`INDEX_SIGNING_KEY` secret, checks the signature as Paperboat would (against `index.toml`'s `[signing] key`), and
commits `SHA256SUMS` and `SHA256SUMS.sig`. Without the secret it only notes that the index isn't signed.

To check locally, from a paperboat checkout: `scripts/check_index.py <this folder> [--base origin/main]`.
