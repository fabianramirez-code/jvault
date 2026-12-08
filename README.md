# jvault

A lightweight, cross-platform Java version manager with **verified downloads**, built to be installed in
corporate environments without raising alarms.

> **Status: planning.** Nothing is implemented yet. This document is the project charter: what we will build,
> why, and the rules we will hold ourselves to. Everything described under "Planned" is a goal, not a feature.

## Origin and attribution

jvault is a fork of [Jabba-Team/jabba](https://github.com/Jabba-Team/jabba), itself a community continuation of
[shyiko/jabba](https://github.com/shyiko/jabba). Both are licensed under Apache License 2.0, and so is jvault.
The original copyright notices are preserved in `LICENSE` and `NOTICE`. jvault is **not affiliated with or
endorsed by** the Jabba authors, and uses a different name on purpose.

## Why this fork exists

Jabba is small, simple and useful (about 3,400 lines of Go, one static binary), but its upstream activity is
low and, after reviewing it, it has design gaps that matter in a formal environment:

1. No integrity verification of downloaded JDKs (no checksum or signature checks in the code).
2. The remote index (`Jabba-Team/index`) is an unsigned trust root: whoever controls that repository controls
   which binaries users install.
3. Arbitrary install sources are accepted, including plain `http://`.
4. Redirect-based download URLs (foojay `/redirect`) are followed without verifying the final artifact.
5. Commits and releases are unsigned.

These are design gaps, not known CVEs. Dependency vulnerability scanning has not been run yet and is part of
the first milestone.

## Goals

1. **Safe to approve.** A security reviewer should be able to read the code, the dependency list and the
   release process in an afternoon and not find surprises.
2. **Verified by default.** No JDK is extracted unless its checksum matches a trusted source.
3. **Easy to maintain.** Small codebase, few dependencies, automated updates and checks, so one person can
   keep it healthy.
4. **Lite.** Single static binary, no runtime, no daemon, no admin rights, no telemetry.
5. **Works inside locked-down servers.** Supports internal mirrors and offline use.

### The security premise

No software is 100% secure, and claiming it would be the fastest way to lose a security reviewer's trust.
The real premise is narrower and verifiable:

> **jvault must never be the weak link.** Unless a JDK is compromised at its source (the vendor's own
> build or release pipeline, i.e. an upstream supply-chain attack), a JDK installed through jvault is
> exactly the artifact the vendor published. Nothing jvault does (index, download, redirect, extraction,
> release) may introduce or allow tampering.

In practice that means: a small, explicit threat model, every item in it mitigated and tested, and
everything outside it (such as a compromised vendor) documented honestly as out of scope. The threat model
will live in `docs/THREAT_MODEL.md` and is written before the first line of feature code.

## Non-goals

- Not a general SDK manager (no Maven, Gradle, Node, etc.). Java only.
- No GUI, desktop widgets (for example Rainmeter skins), plugin system or auto-update of the binary itself.
- No telemetry or network calls beyond the configured JDK sources.
- Not a replacement for an enterprise artifact repository. It integrates with one.
- Not maintaining support for end-of-life platforms (for example Windows 386) unless there is a reason.

## Planned work

### Phase 0: Foundation (before any feature)

- [ ] Import upstream history and keep it intact (fork, do not squash), plus `NOTICE` with attribution.
- [ ] Rename module and binary to `jvault`; remove Jabba branding and URLs from code and docs.
- [ ] Write `docs/THREAT_MODEL.md` (assets, actors, trust boundaries, in/out of scope).
- [ ] Write `SECURITY.md` (private reporting channel, response expectations, supported versions).
- [ ] Run `govulncheck` and `go mod` audit on the inherited code; record the baseline.
- [ ] Update Go and all dependencies; pin versions; keep `go.sum` verified.
- [ ] CI: build, test, `go vet`, `staticcheck`, `govulncheck`, with least-privilege token permissions and
      third-party actions pinned by commit SHA.
- [ ] Dependabot (or Renovate) for Go modules and GitHub Actions.
- [ ] Signed commits and tags; branch protection on `main`.

### Phase 1: Verified downloads (the core value)

- [ ] Verify SHA-256 of every JDK archive against checksums from the vendor API (foojay, Adoptium, etc.)
      before extraction. Fail closed: mismatch means abort and delete.
- [ ] Reject `http://` sources by default; require an explicit, loudly named flag to override.
- [ ] Reject custom `name=type+url` sources by default; allow via an explicit opt-in flag or config.
- [ ] Safe archive extraction: protect against path traversal (zip slip), symlink escapes and decompression
      bombs. Add tests with hostile archives.
- [ ] Atomic installs: download to a temp dir, verify, extract, then rename into place. No partial installs.
- [ ] Reproducible, tested behavior on failure (no leftover files, clear error messages).

### Phase 2: Trusted index

- [ ] Decide index model: (a) embedded snapshot per release, (b) signed remote index, or (c) query vendor
      APIs live. Document the decision and trade-offs.
- [ ] If an index is published: sign it (cosign or minisign) and verify the signature in the client with a
      pinned public key.
- [ ] Support a configurable index URL or local file for internal mirrors.
- [ ] Support fully offline use (pre-seeded cache plus local index).

### Phase 3: Enterprise readiness

- [ ] Internal mirror support (JDK artifacts and index served from a company repository such as Artifactory
      or Nexus), with custom CA support and proxy settings.
- [ ] Per-user install only; never require admin or root.
- [ ] Release artifacts: static binaries for linux/amd64, linux/arm64, darwin/arm64, darwin/amd64,
      windows/amd64.
- [ ] Reproducible builds, SBOM (SPDX or CycloneDX), checksums file and signatures for every release,
      SLSA-style provenance attestation.
- [ ] Install instructions that do not use `curl | sh`: download, verify, place. Optional package manager
      manifests (Scoop, Homebrew) later.
- [ ] A one-page "security review pack" in `docs/` for company approval: dependency list, network
      endpoints contacted, files written, permissions used, verification steps.

### Phase 4: Reduce surface and keep it easy to maintain

- [ ] Remove what we do not need (wrapper scripts, unused platforms, dead code, unmaintained dependencies
      such as old `xz` and `yaml.v2` if replaceable).
- [ ] Keep direct dependencies to the minimum; each one justified in `docs/DEPENDENCIES.md`.
- [ ] Table-driven tests for install, verify and extract paths; test coverage gate in CI.
- [ ] A short `CONTRIBUTING.md` and `docs/MAINTENANCE.md` (monthly checklist, how to cut a release,
      how to rotate signing keys).

## Design principles

- **Fail closed.** If verification cannot be completed, nothing is installed.
- **Explicit over implicit.** Any unsafe behavior needs a flag whose name says it is unsafe.
- **Boring technology.** Standard library first; few dependencies; no clever code.
- **Everything documented.** Every network endpoint, every file written, every trust decision.
- **Automate maintenance.** Dependency updates, vulnerability scans and releases run in CI, not from memory.

## Compatibility with Jabba (open question)

Decide in Phase 0 whether jvault keeps Jabba's CLI commands and `~/.jabba` layout (easy migration) or uses
its own `~/.jvault` directory and cleaner command set. Leaning toward a separate directory and a compatible
core command set (`install`, `use`, `ls`, `ls-remote`, `uninstall`, `alias`, `current`).

## Open questions

- Which vendors are supported at launch (Temurin only, or also Zulu, Corretto, GraalVM)? Fewer vendors means
  a smaller trust surface.
- Index model: embedded, signed remote, or live vendor queries (see Phase 2).
- Do we keep `.jabbarc`-style per-project version files, and under which name?
- Windows shell integration approach without registry or admin changes.

## Success criteria

jvault is "done" for 1.0 when:

1. A fresh machine can install it, install a JDK and switch versions with no admin rights.
2. Tampering with an archive, the index or a checksum is detected and the install aborts (covered by tests).
3. `govulncheck` and CI are clean, and every release is signed with an SBOM attached.
4. The security review pack lets a third party verify all of the above without asking us anything.
5. A routine maintenance cycle takes less than one hour per month.

## License

Apache License 2.0. See `LICENSE` and `NOTICE`.

Repository: <https://github.com/fabianramirez-code/jvault>
