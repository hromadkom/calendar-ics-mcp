# Review guide (calendar-ics-mcp)

Reviewers read this first, and agents read it before they push. It adds project detail to the shared review rules; the shared review rules win on conflict. Review against the issue or PR purpose: only the points under "What blocks" hold a verdict. Everything else goes under "Out of scope (not blocking)". Most PRs here are Dependabot updates, which the owner merges after review.

## What blocks

- A requirement from the issue that is missing or broken.
- A real bug or security problem that the change itself introduces.
- A bug fix without a reproducing test committed before the fix, or without a stated reason why it can't be tested and how the fix was verified instead.
- Weakened or skipped tests, or edits to the frozen fixture `tests/fixtures/feed.ics` (and real calendar data must never go into it).
- Examples from this project:
  - `ICS_URL` or `HTTP_BEARER_TOKEN` reaching logs, error messages, tool output, the image or command lines (for example by `Display`ing a ureq error).
  - Anything other than JSON-RPC written to stdout (`println!`, `print!`), a panic across the tool boundary, or a domain error returned as a JSON-RPC error instead of `{ isError: true }`.
  - `eprintln!` anywhere except the `--health` probe in `src/main.rs`: it panics when stderr is closed. Diagnostics go to stderr only through `src/logger.rs`.
  - Results that depend on the host timezone (`chrono::Local`, `±86_400_000` day arithmetic). The suite must pass under `TZ=Pacific/Kiritimati`.
  - Release and version references that don't match reality:
    - the Cargo.toml version differs from the release tag
    - a tag or link with a `v` prefix (tags are `X.Y.Z`)
    - a README image pin to a tag that was never published
  - A minor bump of the `rrule` crate that isn't deliberate and isn't backed by the green fixture suite.

## Out of scope / never worth flagging

- Pinning actions by tag rather than commit SHA, or base images by tag rather than digest. That's the repo's convention and the owner's call; immutable releases already cover the action tags.
- RustSec advisories that can't be reached in this build (for example serde_json `raw_value` advisories with the feature off), and informational "unmaintained" notices (chrono, chrono-tz). Note them, but don't block.
- Crates that get compiled but aren't used (for example foldhash pulled in by a serde_json feature).
- Whether an action's committed `dist/` bundle matches its source.
- Supply-chain changes the owner already accepted: aws-lc-rs and aws-lc-sys replacing ring, with its C build script, after measurement (2026-12-14). Pinning `AWS_LC_SYS_USE_SYSTEM=0` is optional.
- The owner's own merged PRs. Review them only when the owner asks.

## Project-specific checks

- There's no host Rust toolchain; everything runs in Docker:
  - `docker build --target test .` is the hermetic gate: `cargo fmt --check`, `cargo clippy --all-targets --locked -- -D warnings` and `cargo test --locked`.
  - Run it again under `TZ=Pacific/Kiritimati`.
  - CI runs both required checks ("Hermetic gate" and "Release build (musl static)" for amd64 and arm64) on every PR. Check them on the exact head.
- Dependabot cargo PRs:
  - Every Cargo.lock checksum matches crates.io, and nothing is yanked.
  - Sources are crates.io only.
  - Look for new or changed `build.rs` files and proc-macros.
  - Check publishers against the existing owners, and trusted-publishing provenance.
  - Compare RustSec on main with the PR.
  - Read changelogs against the real call sites (the only ureq call is in `src/feed.rs`).
  - New build scripts or crypto providers, publisher changes and lost provenance are the owner's decision. Say so in the verdict.
- Dependabot Docker and Actions PRs: check that the tag resolves to the expected digest or commit, the signature or provenance of the tag, and that the publisher hasn't changed. Read the `action.yml` diff against how the workflow uses the action.
- Size and memory are the point of this project. When a change can grow them (a new TLS backend or crypto provider), compare image size, binary size, cold build time and RSS with main.
- Releases:
  - The tag `X.Y.Z` matches Cargo.toml.
  - CHANGELOG link references resolve: to the tag of the version, or to a commit for a version that was never tagged (0.3.0 and 0.2.0).
  - README image pins exist on Docker Hub.
- Things Dependabot can't see:
  - the `dev` compose `rust:<version>-slim` image (keep it in sync with `rust-toolchain.toml`)
  - new composite actions, which need a directory entry in `.github/dependabot.yml`
