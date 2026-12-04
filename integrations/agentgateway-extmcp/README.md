<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau <sebastienrousseau@users.noreply.github.com> -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# agentgateway-extmcp

An [agentgateway](https://github.com/agentgateway/agentgateway) `mcpGuardrails`
processor that gates MCP backends on passmcp attestations.

agentgateway can hand every MCP method to an external policy server over
gRPC before forwarding it (the `ExtMcp` service in `proto/ext_mcp.proto`).
This processor answers those calls from a table of passmcp attestations —
one in-toto statement per backend — verified offline at startup against a
policy. A backend whose statement is missing, invalid, about a different
endpoint, below the score floor, or failing a check in a disqualifying
category is denied with a reason that names it; everything else passes.

It is an example integration, small on purpose: a few hundred lines around
the [`attestation`](../../attestation) package, which is the same code any
Go consumer embeds to verify a statement. Nothing here re-implements
verification.

## What it decides

For each backend named in `McpRequest.service_names`, in order:

| Condition | Answer |
|---|---|
| Method is in `passthroughMethods` | `Pass`, no table lookup |
| Backend not in `targets` | deny `no attestation configured` (or pass when `requireAttestation: false`) |
| Statement unreadable, fails `Parse`/`Validate`, or does not `Cover` the configured endpoint | deny `attestation unusable: …` (or pass when `requireAttestation: false`) |
| `minScore > 0` and the statement has no score, or a lower one | deny `score N is below the minimum M` |
| Any verdict with `status: fail` whose phase is in `denyFailIn` | deny `failing checks in category X (ids)` |
| Otherwise | `Pass`; scores ride along in the result's `metadata` under `passmcp.<target>` |

Denials are `AuthorizationError` with code `PERMISSION_DENIED` and the
reason. What the MCP client receives depends on the method:

- **`tools/call`**: a successful JSON-RPC response whose result is a
  tool error, `isError: true`, with the reason as its text content. The
  model reads why the call was refused, as it would any failed tool.
- **Every other method**: JSON-RPC error `-32001` carrying the reason.

That is agentgateway's mapping, not this processor's: `translate_error`
in `crates/agentgateway/src/mcp/guardrails/client.rs` turns
`PERMISSION_DENIED` into `-32001`, and `jsonrpc_error_body` in
`crates/agentgateway/src/mcp/mod.rs` rewrites a rejected `tools/call`
through `tool_error_body` (agentgateway commit `ff8685e`). A client that
looks only for JSON-RPC errors will not see a denied tool call as one.

`CheckResponse` always passes: the attestation is about the server, not
about one response.

A processor with no configuration loaded answers with gRPC `UNAVAILABLE`
rather than a decision, so the gateway's `failureMode` decides what
happens, not this code. Under `failClosed` the gateway reports that as a
JSON-RPC internal error, for `tools/call` too.

## Running it

Install a release, or run it from a checkout of this
directory:

```sh
go install satellion.com/passmcp-reporting/integrations/agentgateway-extmcp/cmd/agentgateway-extmcp@v0.0.11
agentgateway-extmcp -config example/config.json \
  -tls-cert tls.crt -tls-key tls.key

go run ./cmd/agentgateway-extmcp -config example/config.json \
  -listen 127.0.0.1:4400 -plaintext   # a gateway on the same host only
```

The listener serves TLS, and the processor refuses to start without a
key pair unless `-plaintext` asks for no TLS on a loopback address; see
[TLS](#tls).

Or as a container. Every release publishes a multi-arch image with
SLSA build provenance, and this directory builds the same image. It
listens on all interfaces inside the container, over TLS, and reads its
configuration from `/etc/extmcp/config.json` and its key pair from
`/etc/extmcp/tls.crt` and `/etc/extmcp/tls.key`. Mount a directory
holding all three, readable by the image's user, uid 65532:

```sh
docker run --rm -p 4400:4400 -v "$PWD/extmcp:/etc/extmcp:ro" \
  ghcr.io/sebastienrousseau/passmcp-agentgateway-extmcp:0.0.11
gh attestation verify oci://ghcr.io/sebastienrousseau/passmcp-agentgateway-extmcp:0.0.11 --owner sebastienrousseau

docker build -t agentgateway-extmcp .   # or build it from this directory
```

Shell completions come from the flag set:

```sh
agentgateway-extmcp -completion bash > /etc/bash_completion.d/agentgateway-extmcp
agentgateway-extmcp -completion zsh > "${fpath[1]}/_agentgateway-extmcp"
agentgateway-extmcp -completion fish > ~/.config/fish/completions/agentgateway-extmcp.fish
```

Flags: `-config` (required), `-listen` (default `127.0.0.1:4400`; use
`0.0.0.0:…` in a container), `-tls-cert` and `-tls-key` (required;
see below), `-plaintext` (no TLS, loopback only; see below),
`-reload-interval` (default off), `-max-bytes`
(default 1 MiB per statement), `-fetch-timeout` (default 10s),
`-log-level`, and `-completion` (print a shell completion script).
Diagnostics are JSON lines on stderr.

Statements are read once at startup. `SIGHUP` re-reads the configuration
and every statement; `-reload-interval` does the same on a timer. A
reload whose configuration does not parse is logged and the previous
table stays in service.

### TLS

The gRPC listener serves TLS. Without `-tls-cert` and `-tls-key` the
processor refuses to start, and says so. (Until 0.0.5 it served
plaintext instead; the [changelog](../../CHANGELOG.md) has the
migration.)

```text
agentgateway-extmcp: no TLS key pair: give -tls-cert and -tls-key, or -plaintext to serve without TLS on a loopback -listen address (127.0.0.0/8, ::1 or localhost)
```

```sh
agentgateway-extmcp -config config.json -listen 0.0.0.0:4400 \
  -tls-cert /etc/extmcp/tls.crt -tls-key /etc/extmcp/tls.key
```

- Both flags take PEM files: the certificate chain, leaf first, and its
  private key. Naming one without the other is refused at startup, as is
  a key that does not match the certificate or a file that is not
  there, so a processor that is listening is one that is serving TLS.
- The listener accepts TLS 1.2 and 1.3, nothing older. The cipher suites
  are the Go standard library's defaults.
- The key pair is reloaded without a restart. `SIGHUP`, and each
  `-reload-interval` tick, re-read both files along with the
  configuration and the attestations; the next connection is served the
  new certificate, and connections already open keep theirs. A pair that
  does not load on reload (a key that does not match, a file caught
  half-written) is logged and the certificate in service stays, so
  rotating with cert-manager or an ACME client needs no restart and no
  gap in the gate.
- The processor does not authenticate its clients: there is no mutual
  TLS. Restrict who can reach the port with the network, as for any
  internal gRPC service.

**Plaintext, for a gateway on the same host.** `-plaintext` serves
without TLS, and only on a loopback `-listen` address:

```sh
agentgateway-extmcp -config config.json -listen 127.0.0.1:4400 -plaintext
```

- The address must be a literal loopback IP (`127.0.0.0/8`, `::1`) or
  the name `localhost`. A wildcard (`0.0.0.0`, `::`, or an empty host),
  a routable address and every other host name are refused before
  anything is bound. A host name is refused even when it resolves to
  `127.0.0.1` today: what it resolves to is DNS's or `/etc/hosts`'s to
  change, so it is no evidence the listener stays on this host, and the
  check fails closed. `localhost` is checked again once bound: a
  listener it did not put on loopback is closed, not served.
- `-plaintext` beside `-tls-cert` or `-tls-key` is refused: one of them
  would be ignored, and which one is not something to guess.
- In a container, loopback is the container's own. `-plaintext` there
  suits a sidecar that shares the gateway's network namespace, such as
  a second container in the same Kubernetes pod; replace the image's
  arguments to use it:

  ```sh
  docker run ... ghcr.io/sebastienrousseau/passmcp-agentgateway-extmcp:0.0.11 \
    -config /etc/extmcp/config.json -listen 127.0.0.1:4400 -plaintext
  ```

On the gateway side, the processor entry's `policies.backendTLS` makes
agentgateway connect over TLS. Set it whenever the processor serves
TLS: a gateway that does not negotiate TLS with it gets a gRPC error,
which `failClosed` turns into a rejected call (`on_grpc_error` in
`crates/agentgateway/src/mcp/guardrails/client.rs`). `root` names the
CA bundle to check the certificate against when it is not publicly
trusted, and `hostname` the name to verify and send as SNI when `host`
is not one the certificate carries:

```yaml
        - kind: remote
          host: extmcp.internal:4400
          failureMode: failClosed
          policies:
            backendTLS:
              root: /etc/agentgateway/extmcp-ca.pem
              # hostname: extmcp.internal
```

The fields are agentgateway's `LocalBackendTLS`
(`crates/agentgateway/src/http/backendtls.rs`), and a `remote`
processor's `policies` accept `backendTLS` (the `deser_local_config`
test in `crates/agentgateway/src/mcp/guardrails/mod.rs`), at
agentgateway commit `ff8685e`.

### Configuration

[`example/config.json`](example/config.json):

```json
{
  "targets": {
    "github": {
      "attestation": "https://attestations.example.com/github-mcp.intoto.json",
      "endpoint": "https://api.githubcopilot.com/mcp/",
      "transport": "http"
    }
  },
  "policy": {
    "minScore": 70,
    "denyFailIn": ["auth", "protocol"],
    "requireAttestation": true
  },
  "passthroughMethods": ["initialize", "ping"]
}
```

- `targets` keys are agentgateway backend names, exactly as they appear
  in the gateway's `mcp.targets[].name`.
- `attestation` is a file path or an `https://` URL. `http://` is
  refused, and so is a redirect from `https://` to `http://`; a
  statement that could be swapped in transit is not evidence.
- `endpoint` and `transport` describe the server passmcp evaluated. They
  are checked through the statement's subject digest (`Covers`), not by
  string comparison, so a statement about one server cannot be pointed
  at another.
- `denyFailIn` names verdict phases, such as `auth`, `protocol`,
  `tools`; see passmcp's check inventory for the list.

### Pointing agentgateway at it

[`example/agentgateway.yaml`](example/agentgateway.yaml) is a complete
local configuration, for a processor on the same host started with
`-listen 127.0.0.1:4400 -plaintext`; its comments show the
`backendTLS` lines for a processor serving TLS. The relevant part:

```yaml
mcp:
  policies:
    mcpGuardrails:
      processors:
        - kind: remote
          host: 127.0.0.1:4400
          failureMode: failClosed
          methods:
            tools/call: request
            resources/read: request
            prompts/get: request
```

`methods` is the gateway's allowlist; methods it does not match never
reach the processor. `failClosed` is the setting that makes the gate a
gate.

- **Put `mcpGuardrails` under `mcp.policies` or a route, not on a
  target.** agentgateway rejects it on an `mcp.targets[]` entry with
  ``unknown field `mcpGuardrails` ``, because MCP policies apply to the
  whole target set. Gating is still per backend: the gateway names the
  backends a request touches in `service_names`, and the processor
  decides for each.
- **Leave `tools/list` out of `methods` unless every target is
  attested.** One listing spans every target, so its `service_names`
  carries all of them, and a single unattested backend denies the whole
  listing. The agent then sees no tools at all, from attested backends
  included. Calls to an unattested backend are denied either way.
- **Check `denyFailIn` against what your servers actually fail.**
  `protocol` covers checks such as `protocol.origin`, which a local
  server that accepts any `Origin` fails. Such a server is denied under
  the example policy even when its score clears `minScore`. That is the
  intended reading of the policy, not a processor fault.

## Out of scope

- **Signature verification.** The processor checks that a statement is
  well-formed, self-consistent and about the configured server; it does
  not check who signed it. Verify a DSSE envelope with your existing
  tooling (cosign, in-toto) before placing the statement where this
  processor reads it, or serve it from a location only your pipeline can
  write. The `attestation` package is the payload half of that pipeline
  on purpose.
- **Client authentication.** The listener serves TLS with `-tls-cert`
  and `-tls-key` (or, with `-plaintext`, nothing, on loopback only) but
  does not ask the gateway for a certificate. Its
  answers carry no secret, only a decision and a score; restrict who can
  reach it with the network.
- **Response inspection and request mutation.** Both are in the wire
  contract and neither is used.

## Development

```sh
make            # vet, lint, test
make test-race
make generate   # regenerate gen/extmcp from proto/ext_mcp.proto
```

The module is nested: it has its own `go.mod` so the root module stays
free of dependencies. Its `require` names the passmcp-reporting release it
builds against when installed. Inside this checkout, the repository's
`go.work` makes it build against the verifier at the same commit
instead. A `replace` directive would do the same, but `go install`
refuses any module that carries one, and `make integrations` and CI
fail if one appears. A change to the verifier that the processor needs
therefore ships in two releases: the verifier first, then the processor
requiring it. Lint uses the
repository's `.golangci.yml`. Generated bindings are committed; see
[`proto/README.md`](proto/README.md) for their provenance.
