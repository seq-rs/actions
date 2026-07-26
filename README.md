# actions

Shared GitHub Actions for the `seq-rs` repos. The point is to depend on as little as possible:
every action here is a composite action made of `bash` plus tools already on the runner
(`rustup`, `cargo`, `git`, `gh`, `curl`, `tar`).

Third-party code used, and why:

| Dependency | Where | Why it is acceptable |
| --- | --- | --- |
| `actions/cache` | `rust-cache` | GitHub-owned, pinned by commit SHA. The runner cache service has no REST equivalent, so there is no way to avoid it. |
| `git-cliff` release binary | `git-cliff-release` | Downloaded over HTTPS and checked against a SHA-512 pinned in this repo. A tampered upstream release fails the checksum instead of executing. |

Nothing else is fetched, and no action outside the `actions/` org is referenced.

## Actions

### `rust-toolchain`

Installs a toolchain with the runner's `rustup` and makes it the default.

```yaml
- uses: seq-rs/actions/rust-toolchain@v1
  with:
    toolchain: stable      # stable | beta | nightly | 1.85.0 | nightly-2025-01-01
    profile: minimal       # minimal | default | complete
    components: clippy, rustfmt
    targets: ''            # comma or space separated triples
    override: 'false'      # true exports RUSTUP_TOOLCHAIN, beating a rust-toolchain.toml
```

Outputs: `version` (resolved `rustc` release), `cachekey` (short hash of `rustc -vV`).

A `rust-toolchain.toml` in the repo wins by default, since a repo pin is usually deliberate.
Set `override: 'true'` when the workflow is the authority, for example a nightly-only job.

### `rust-cache`

Caches the cargo registry, the cargo git database and the workspace target directories.

```yaml
- uses: seq-rs/actions/rust-cache@v1
  with:
    workspaces: '.'          # space or newline separated workspace roots
    prefix: v1               # key namespace; bump to invalidate everything
    key: ''                  # extra key material, e.g. ${{ matrix.features }}
    cache-targets: 'true'
    cache-bin: 'true'        # $CARGO_HOME/bin, keeps cargo-installed tools
    save: 'true'             # false for read-only jobs
    incremental: 'false'     # exports CARGO_INCREMENTAL=0 unless true
```

Outputs: `cache-hit`, `cache-key`.

Run it **after** the toolchain action: the key includes `rustc -vV`, so `rustc` has to exist.
The key also covers every `Cargo.toml`/`Cargo.lock`, `rust-toolchain*`, `.cargo/config.toml` and
the build-affecting env vars (`RUSTFLAGS`, `RUSTDOCFLAGS`, `RUSTC_WRAPPER`, `CARGO_BUILD_TARGET`,
`CARGO_PROFILE`). Fallback restores stay within the same toolchain hash.

Difference from `Swatinem/rust-cache`: that action prunes stale dependency artifacts out of
`target/` before saving. A composite action cannot register a post step of its own, so this one
does not prune. Instead the key rotates on any manifest or lockfile change, which keeps entries
from growing across dependency bumps. Caches unused for 7 days are evicted by GitHub anyway.
If a cache ever does go stale, bump `prefix`.

### `git-cliff-release`

Renders the pushed tag's changelog section with the repo's `cliff.toml` and publishes it as a
GitHub release.

```yaml
- uses: seq-rs/actions/git-cliff-release@v1
  with:
    config: cliff.toml
    tag: ''                          # defaults to the pushed tag
    args: --latest --strip all       # git-cliff args for the notes
    changelog-file: ''               # also render the full changelog here
    create-release: 'true'
    title: ''                        # defaults to the tag
    draft: 'false'
    prerelease: auto                 # auto = true when the tag has a -suffix
    files: ''                        # extra assets, globs allowed
    git-cliff-version: 2.13.1
    token: ${{ github.token }}
```

Outputs: `tag`, `notes-file`, `release-url`.

Requirements:

- `permissions: contents: write` on the job.
- `fetch-depth: 0` in the checkout. git-cliff needs tags and history. A shallow checkout is
  unshallowed automatically, but fetching it correctly the first time is cheaper.
- If `cliff.toml` has a `[remote.github]` section, git-cliff calls the GitHub API and **panics**
  on an unauthenticated 403. The action passes `token` through as `GITHUB_TOKEN` for this.

An existing release for the tag is updated rather than duplicated, so re-running a failed
release job is safe.

#### Upgrading git-cliff

The pinned checksums live in `git-cliff-release/checksums/git-cliff-<version>.sha512`. To move to
a new version, add a file for it and change the `git-cliff-version` default:

```bash
V=2.14.0
for t in x86_64-unknown-linux-gnu x86_64-unknown-linux-musl \
         aarch64-unknown-linux-gnu aarch64-unknown-linux-musl \
         x86_64-apple-darwin aarch64-apple-darwin; do
  curl -sL "https://github.com/orhun/git-cliff/releases/download/v$V/git-cliff-$V-$t.tar.gz.sha512"
done > git-cliff-release/checksums/git-cliff-$V.sha512
```

Those `.sha512` files come from the same release, so they prove nothing on their own. The value is
in pinning: once a checksum is committed here, a later change upstream cannot go unnoticed. Check
the upstream diff before bumping.

An unknown version fails fast instead of running an unverified binary.

## Usage in sibling repos

CI:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  CARGO_TERM_COLOR: always

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: seq-rs/actions/rust-toolchain@v1
        with:
          components: clippy
      - uses: seq-rs/actions/rust-cache@v1
      - run: cargo check --workspace
      - run: cargo test --workspace
      - run: cargo clippy --workspace -- -D warnings
```

Release on tag push:

```yaml
name: Release

on:
  push:
    # v1.2.3 only. A bare "v*" also matches moving major tags like v1.
    tags: ["v*.*.*"]

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
      - uses: seq-rs/actions/git-cliff-release@v1
```

## Versioning

Callers pin `@v1`. `v1` is a moving major tag; `v1.2.3` tags are immutable. After a release,
repoint the major:

```bash
git tag -f v1 v1.2.3
git push -f origin v1
```

Breaking an input contract means `v2`, not a `v1` retag.
