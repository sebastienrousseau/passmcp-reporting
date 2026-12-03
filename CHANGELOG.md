<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau <sebastienrousseau@users.noreply.github.com> -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Changelog

All notable changes to passmcp-reporting are documented here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
versions are [Semantic Versioning](https://semver.org/) shaped.

**This repository carries passmcp's version.** It is in lockstep with
[passmcp](https://github.com/sebastienrousseau/passmcp): every release here is
a passmcp release, whatever changed in this tree, and a release here with
nothing in it is the version rule working. Because passmcp imports this
module, this repository tags first.

## [0.0.11] - 2026-12-03

In lockstep with passmcp 0.0.11, which brings MCP `2026-07-28`
conformance and ClusterFuzzLite fuzzing to the family. The verifier
packages (`attestation`, `a2a`, `graph`, `spec`) are unchanged from
0.0.10: a statement 0.0.10 accepts, 0.0.11 accepts, and the reverse.
This repository tags first, so passmcp 0.0.11 can require it.

### Added

- **ClusterFuzzLite fuzzes every pull request.** The three `FuzzParse`
  targets (`attestation`, `a2a`, `graph`) are built with libFuzzer and
  AddressSanitizer (`.clusterfuzzlite/`) and fuzzed for five minutes per
  pull request (`cflite_pr.yml`); before, `go test` only replayed their
  seeds. The actions are pinned by commit and the OSS-Fuzz builder image
  by digest, and `DEVELOPMENT.md` records them.

### Changed

- **The agentgateway processor requires passmcp-reporting 0.0.10**, from
  0.0.9 ([#39](https://github.com/sebastienrousseau/passmcp-reporting/pull/39)).
  A release cannot require itself (ADR 0002), so 0.0.10 is the newest it
  can name.
- **The processor image builds on Go 1.27.4**: its build stage moves from
  `golang:1.27.3-bookworm` to `golang:1.27.4-bookworm`, pinned by its
  index digest ([#38](https://github.com/sebastienrousseau/passmcp-reporting/pull/38)).
- **GitHub Actions updated**: `actions/setup-go` 7.1.0,
  `github/codeql-action` 4.39.5 and `DavidAnson/markdownlint-cli2-action`
  25.1.0, pinned by commit ([#41](https://github.com/sebastienrousseau/passmcp-reporting/pull/41)).

### Security

- **The processor floors `golang.org/x/net` at v0.62.0.** It resolved
  v0.60.0, affected by GO-2026-6860 and GO-2026-6866 (both in
  `x/net/html`), which OpenSSF Scorecard reported. govulncheck found
  neither on a reachable path; `x/sys` moves to v0.49.0 and `x/text` to
  v0.43.0 with it. The verifier module still has no dependency.

- **Go 1.26.11 is the minimum toolchain**, from 1.26.9. The `go`
  directive moves so no build resolves a standard library affected by
  GO-2026-6809 (`crypto/x509`, fixed in 1.26.10) or GO-2026-6859
  (`net/http`, fixed in 1.26.11). govulncheck found neither reachable
  from this module under 1.26.9; the floor keeps every build off the
  affected standard library.

## [0.0.10] - 2026-11-13

In lockstep with passmcp 0.0.10, which brings the six Apache-2.0 language SDKs
(`passmcp-sdk-go`, `passmcp-sdk-python`, `passmcp-sdk-java`, `passmcp-sdk-cpp`,
`passmcp-sdk-typescript`, and `passmcp-sdk-rust`) into the released family
stream alongside the existing nine repositories. The verifier packages are
unchanged from 0.0.9; the processor's image and module move to 0.0.10.

### Changed

- **The agentgateway processor requires passmcp-reporting 0.0.9.** A release
  cannot require itself (ADR 0002), so with 0.0.9 tagged on the module proxy
  `integrations/agentgateway-extmcp/go.mod` moves from `v0.0.8` to `v0.0.9`.
- **README family table lists all 15 lockstep repositories** at `0.0.10`,
  including the six Apache-2.0 MCP SDKs that verify `mcp-evaluation/v1`
  statements against this repository's schema and fixture.

## [0.0.9] - 2026-11-12

In lockstep with passmcp 0.0.9. The verifier packages are unchanged
from 0.0.8; the processor's image and module move to 0.0.9.

### Security

- **The processor image builds on Go 1.27.3.** Its build stage moved
  from `golang:1.27.2-bookworm` to `golang:1.27.3-bookworm`, pinned by
  its index digest.
- **The manual's build lock floors `certifi` at 2026.10.19.**
  `docs/requirements.in` sets `certifi>=2026.10.19` and
  `docs/requirements.txt` resolves `2026.10.23` (GHSA-6q48-6c7w-9gw2,
  PYSEC-2026-4320). Neither the Go verifier module nor the processor
  container image uses Python.

### Changed

- **The agentgateway processor requires passmcp-reporting 0.0.8 and
  gRPC 1.85.0.** A release cannot require itself, so 0.0.8 shipped the
  processor against the 0.0.7 verifier ([ADR 0002](docs/adr/0002-processor-nested-module-via-go-work.md));
  it now requires `v0.0.8` and upgrades `google.golang.org/grpc` from
  `1.83.2` to `1.85.0`. The verifier packages are unchanged from 0.0.6
  to 0.0.9, so attestations are checked identically.

## [0.0.8] — 2026-10-18

In lockstep with passmcp 0.0.8. The verifier packages are unchanged
from 0.0.7; the processor's image and module move to 0.0.8.

### Changed

- **The agentgateway processor requires passmcp-reporting 0.0.7.** A
  release cannot require itself, so 0.0.7 shipped the processor against
  the 0.0.6 verifier (ADR 0002); with 0.0.7 tagged, the processor now
  requires the newest release, as every other family member does. The
  verifier packages are unchanged from 0.0.6 to 0.0.7, so attestations
  are checked exactly as before. A build from this tree was never
  affected: `go.work` uses the checkout.

## [0.0.7] — 2026-10-16

In lockstep with passmcp 0.0.7. The processor was not published at
0.0.6 (that release run stopped at the missing CHANGELOG heading), so
its image and module move from 0.0.5 to 0.0.7.

### Security

- **Go 1.26.9 is the minimum toolchain.** The `go` directive in
  `go.mod`, the processor's `go.mod`, `go.work` and `tools/go.mod` named
  1.26.8, the toolchain CI tests on. Under it, govulncheck reports nine
  standard-library vulnerabilities the processor reaches, in `net/http`,
  its HTTP/2 client, `net/textproto` and `crypto/tls` (GO-2026-6603,
  -6605, -6607, -6608, -6610, -6611, -6612, -6613 and -6617), all fixed
  in 1.26.9. The verifier packages use none of them. The README's
  toolchain badge and `DEVELOPMENT.md` follow.
- **The processor image builds on Go 1.27.2.** Its build stage was
  `golang:1.27.1-bookworm`, whose standard library has the same
  advisories, fixed in 1.27.2: govulncheck reports eight the processor
  reaches under 1.27.1 and none under 1.27.2. The stage is
  `golang:1.27.2-bookworm`, pinned by its current index digest.

### Changed

- **The processor links the v0.0.6 verifier.** Its `go.mod` still
  required passmcp-reporting v0.0.5, so `go install` and the image
  checked attestations with a verifier that recognises only sha256
  subject digests and refused a valid statement carrying sha512
  ([ADR 0003](docs/adr/0003-subject-digest-sha256-or-sha512.md)). It
  now requires v0.0.6.

- **`scripts/apidoc`'s `check` is within the complexity ceilings**
  ([#13](https://github.com/sebastienrousseau/passmcp-reporting/issues/13)).
  Parsing a package directory moved into its own function, which takes
  `check` from cognitive complexity 17 to within 15, and its line is
  gone from `scripts/complexity-baseline.txt`. `make apidoc` reports
  the same identifiers and errors as before.

- **The processor's `Policy.Evaluate` is within the complexity
  ceilings**
  ([#14](https://github.com/sebastienrousseau/passmcp-reporting/issues/14)).
  The decision without a statement, the score minimum and the
  failing-check reason are separate functions, which takes `Evaluate`
  from cognitive complexity 16 to within 15; its line is gone from
  `scripts/complexity-baseline.txt`. Every decision and reason is
  unchanged.

## [0.0.6] — 2026-10-12

### Changed

- **Breaking: `Validate` and `Covers` accept a sha512 subject digest
  beside, or instead of, sha256**
  ([#10](https://github.com/sebastienrousseau/passmcp-reporting/issues/10),
  [ADR 0003](docs/adr/0003-subject-digest-sha256-or-sha512.md)). In both
  `attestation` and `a2a`, every `sha256` and `sha512` entry the subject
  carries is recomputed from the target descriptor and must match, and
  at least one must be present. A statement valid only by its `sha512`
  digest is now accepted; one whose `sha512` does not match is now
  refused even when its `sha256` does, where it used to be accepted
  unchecked; a subject with only an unknown algorithm is refused, as
  before. `SubjectFor` still writes `sha256` alone and `graph.ServerID`
  still reads it, so what passmcp produces does not change. The errors
  now say "no sha256 or sha512 digest" and name the algorithm that does
  not match.
- **Breaking: the agentgateway processor serves TLS by default, and
  refuses to start without a key pair.** Until 0.0.5 a processor
  started without `-tls-cert` and `-tls-key` served plaintext, and the
  container image did so on every interface. It now stops with an error
  naming `-tls-cert`, `-tls-key` and `-plaintext`. Plaintext is an
  explicit opt-in, `-plaintext`, accepted only on a loopback `-listen`
  address (`127.0.0.0/8`, `::1` or `localhost`) and never beside a key
  pair; a wildcard, a routable address or any other host name is
  refused, since a name's resolution is not evidence the listener stays
  on the host. The image's default arguments now name
  `/etc/extmcp/tls.crt` and `/etc/extmcp/tls.key`. To migrate, do one
  of:
  - **Mount a key pair.** Run the binary with `-tls-cert` and
    `-tls-key`, or put `tls.crt` and `tls.key` beside `config.json` in
    the directory mounted at `/etc/extmcp`, readable by uid 65532. Set
    `policies.backendTLS` on the gateway's processor entry, with `root`
    naming the CA when the certificate is not publicly trusted; the
    processor's README shows it.
  - **Use `-plaintext` on loopback** for a processor on the same host as
    the gateway, or a sidecar sharing its network namespace (a second
    container in the same pod): `-listen 127.0.0.1:4400 -plaintext`. In
    the image, pass `-config /etc/extmcp/config.json -listen
    127.0.0.1:4400 -plaintext` as its arguments, which replace the
    defaults.

## [0.0.5] — 2026-10-01

### Added

- **A roadmap**, `ROADMAP.md`: the maintainer's current intent for the
  next twelve months and what the repository will not do, each line
  linked to the decision it comes from.
- **The security model and assurance case**, in
  `docs/security-model.md`: the threat model, the trust boundaries of
  the verifier and of the processor, the secure design principles and
  common weaknesses with the test that counters each, and the security
  review of 2026-09-30 with its findings.
- **How to verify a release**, in `docs/signing.md`: the SSH-signed
  tags against the maintainer's published signing keys, the Go checksum
  database, and the processor image's build provenance with
  `gh attestation verify`, each command run against v0.0.4.
- **A fuzz target for the A2A parser.** `a2a.FuzzParse` checks what
  `attestation.FuzzParse` and `graph.FuzzParse` already check for the
  other two formats: `Parse` never panics, and an accepted statement
  covers its own agent and survives `Marshal` byte for byte.
- **The agentgateway processor serves TLS.** `-tls-cert` and `-tls-key`
  put its gRPC listener behind TLS 1.2 or later; without them it stays
  plaintext, for loopback. A certificate without its key, or a key that
  does not match, is refused before the processor listens.

- **The processor reloads its TLS key pair without a restart**
  ([#12](https://github.com/sebastienrousseau/passmcp-reporting/issues/12)).
  `SIGHUP` and `-reload-interval` re-read `-tls-cert` and `-tls-key`
  with the configuration and the attestations; the next connection is
  served the new certificate. A pair that does not load is logged and
  the certificate in service stays, so rotating with cert-manager or an
  ACME client no longer opens a gap in the gate.
- **Tests for `scripts/readme-check.sh`**
  ([#11](https://github.com/sebastienrousseau/passmcp-reporting/issues/11)).
  `scripts/test/readme-check.bats` has a case for every rule the script
  enforces, each shown to fail when that rule is taken out of the
  script.
- **A complexity gate that only ratchets down.** `make complexity`
  holds every function to cyclomatic 10, cognitive 15 and 60 lines, and
  every hand-written Go file to 500 lines, against
  `scripts/complexity-baseline.txt`, the five functions already over;
  a new or worse offender fails, and so does a fixed one left in the
  baseline. It runs as the Lint job's last step.

### Changed

- **The complexity ceilings in `.golangci.yml` are the portfolio's**:
  `gocyclo` 10 (was 15), `gocognit` 15 (was 20), `funlen` 60 lines (was
  80). The three run in `make complexity` rather than `make lint`.
- **CI's tools are pinned.** `govulncheck` (v1.8.0) and `gorelease`
  are built from `tools/go.mod` instead of `@latest`, so a check no
  longer changes with a release nobody reviewed; Dependabot proposes the
  bumps. `make vulncheck` runs the scan locally as CI does. This closes
  SR-11 in the security review.

### Fixed

- **The published schemas name their copyright holder.** Each
  `spec/**/*.schema.json` `$comment` said the licence and not whose
  copyright it is; `scripts/specgen` now writes both.
- **The copied ExtMcp proto carries its own copyright and licence.**
  `integrations/agentgateway-extmcp/proto/ext_mcp.proto` has an SPDX
  header naming the agentgateway authors and the upstream commit, and
  the regenerated bindings carry it; the licence no longer lives only in
  `REUSE.toml`.
- **SECURITY.md no longer claims the whole project has no network, no
  files and no dependencies.** That holds for the verifier packages;
  `graph` reads and writes its store file, and the processor is a
  network service with dependencies.
- **A denial no longer repeats the attestation URL, or an unbounded
  quote of the statement.** When a fetch failed, the reason sent to
  every MCP client denied that target included the full URL, whose query
  can be a credential in a presigned URL; it now names only the failure.
  The reason for an unusable attestation is cut at 512 bytes, since it
  can quote a statement up to `-max-bytes` long.
- **The processor no longer follows a redirect off https.** An https
  attestation URL whose server redirected to `http://` was fetched over
  plain http, where the statement could be swapped in transit, although
  an `http://` URL in the configuration is refused. A redirect is now
  followed only to another https URL.
- **The processor's README describes what a denial looks like.** It
  said every denial reaches the MCP client as JSON-RPC error `-32001`;
  current agentgateway answers a denied `tools/call` with an `isError`
  tool result carrying the reason, and uses `-32001` for other methods.
- **The API Compatibility check passes on main after a release.** It
  compared HEAD with the tag on HEAD itself, and failed whenever gorelease
  could not suggest a version because the module proxy did not yet list
  that tag as newest, which turned main red after v0.0.4 (run
  36686509680). It now compares against the last root release before
  HEAD, and gorelease declining to suggest a version is not a failure;
  an incompatible change or a gorelease that could not load the packages
  still is. `scripts/test/api-check.bats` covers each case.
- **The processor tag's release run waits for its image.** Both tags are
  pushed together, so that run could start before the root tag's run had
  published the processor image and failed at once, although the page
  was published correctly. It now waits up to 20 minutes for the image.
- **The manual's footer links to the author**: "© 2026 Sebastien
  Rousseau" to <https://sebastienrousseau.com/>.

## [0.0.4] — 2026-09-30

### Added

- **A README demo**, rendered from `.github/demo.tape` by `make demo`: the
  verifier checking a sample MCP attestation and a sample A2A attestation
  offline, and reporting each one's score and failing check.

### Changed

- **Release pages are published in the family layout** by the release
  workflow itself (Highlights, What's Changed, Checksums, Full Changelog),
  so no page is rewritten by hand after a release.

## [0.0.3] — 2026-09-30

The family's third release. Nothing a consumer imports changed: the
`attestation`, `a2a`, `graph` and `spec` packages, the schemas and the
predicates are the 0.0.2 ones, and `Validate` accepts exactly what it
accepted. The agentgateway processor is unchanged.

### Added

- **Fuzz targets for the two parsers that read untrusted input.**
  `attestation.FuzzParse` and `graph.FuzzParse` check that `Parse`
  never panics and that anything it accepts survives `Marshal` and a
  second `Parse` byte for byte; a statement must also still cover its
  own target, and a graph's edges must still resolve to its nodes.

## [0.0.2] — 2026-09-29

The family's second release. Nothing a consumer imports changed: the
`attestation`, `a2a`, `graph` and `spec` packages, the schemas and the
predicates are the 0.0.1 ones, and `Validate` accepts exactly what it
accepted.

### Changed

- **The agentgateway processor requires the released verifier.** Its
  `go.mod` names `satellion.com/passmcp-reporting v0.0.1` instead of a
  pseudo-version of an untagged commit, and
  `scripts/verify-release-versions.sh` fails when it names a
  pseudo-version or a release newer than the one being cut
  ([ADR 0002](docs/adr/0002-processor-nested-module-via-go-work.md)).
- **The processor's gRPC moves to v1.83.2, clearing GO-2026-6443**
  (CVE-2026-84445): a client that omits the `:authority` and `Host`
  headers could panic the processor's gRPC server. v1.84.0 has no fixed
  release; v1.83.2 is the fixed release on the line before it. CI now
  runs govulncheck on the processor module too, which `./...` from the
  root never reached.
- **`make family` accepts the family standard's status names.** The
  manifest's `released` counts as `shipping` did, and both are accepted
  while passmcp's main still serves the earlier manifest.
- **Every version-bearing place is checked on every pull request.** CI
  runs `make release-versions`, which now also covers the release notes,
  `CITATION.cff` and the README's family sentence.

### Added

- **A coverage badge measured by CI.** `make coverage-badge` writes the
  shields.io endpoint document from the cover profile, and the Manual
  workflow publishes it with the manual on every push to main.
- **An OpenSSF Scorecard workflow and a devcontainer** that boots to a
  working `make build test` with the linter CI pins.
- **The architecture overview in the manual**, moved to
  `docs/ARCHITECTURE.md`, and ADR 0002 recording why the processor is a
  nested module.

## [0.0.1] — 2026-09-29

The first release.

### Added

- **The MCP evaluation attestation and its offline verifier.** The in-toto
  statement a passmcp run writes about an MCP server, its JSON Schema, and
  the verifier a gateway, registry or CI system embeds to check one
  offline, under Apache-2.0.
- **The security graph's data model, `graph`.** Agents, MCP servers, tools,
  identities, discovery sources and attestations, joined by `uses`,
  `exposes`, `authorizes`, `discovered_by` and `attested_by` edges, for
  passmcp-graph to store and passmcp's discovery to write into. IDs are derived
  from what a node is: a server's ID carries the digest its attestation
  subject covers, so ingesting the same evidence twice changes nothing,
  and `Upsert` and `Link` merge rather than duplicate. No type has a field
  a secret could be kept in, and a test walks the model to prove it. The
  encoding is canonical, and a store is one `graph.json` in a directory,
  replaced atomically. The schema is `spec/graph/graph-v1.schema.json`,
  embedded as `spec.GraphSchema`.
- **The A2A evaluation predicate, `a2a`.** The same in-toto envelope and
  verdicts about an agent that speaks the Agent2Agent protocol, under its
  own predicate type (`https://satellion.com/attestation/a2a-evaluation/v1`)
  so an MCP-only consumer refuses it rather than misreading it. `Parse` and
  `Validate` apply the MCP evaluation's rules; the statement records the
  Agent Card's canonical digest, whether it was signed and the key that
  verified it. The schema is `spec/attestation/a2a-evaluation-v1.schema.json`,
  embedded as `spec.A2AAttestationSchema`, and `examples/verify` reads
  either predicate.
