# Angelia spec

Angelia event schema (CloudEvents types, JSON Schema) and OpenAPI specification.

**Status:** 0.x draft. [Angelia](https://github.com/angelia-dev/angelia) v0.3.0 implements spec 0.18.0. It can still change until spec 1.0.0 freezes it (see [Versioning](#versioning) and [proposal 0002](docs/proposals/0002-freeze-spec-v1.md)).

Part of [Angelia](https://github.com/angelia-dev), the self-hosted release event bus. See the [core repository](https://github.com/angelia-dev/angelia) for the design docs.

## Layout

- `schemas/<type>/v<major>.json`: JSON Schema (2020-12) for each event type and major version.
- `examples/valid/<type>/v<major>/`: examples that must validate against their schema.
- `examples/invalid/<type>/v<major>/`: examples that must fail validation against their schema.
- `openapi/angelia.v1.yaml`: OpenAPI 3.1 specification of the REST API (`/v1`). Conventions: [docs/api.md](docs/api.md).
- `.spectral.yaml`: the Spectral ruleset the OpenAPI specification must pass; CI runs it on each pull request and push to `main`.
- `scripts/validate-examples.sh`: validates every example outside `examples/mcp/` and `examples/openapi/`, and every schema. CI runs it on each pull request and push to `main`.
- `webhooks/v1/vectors.json`: Standard Webhooks test vectors for Angelia's webhook sink, described by `schemas/webhooks/v1.json`. See [Webhook test vectors](#webhook-test-vectors).
- `scripts/check-webhook-vectors.py`: recomputes every signature and expected result in the vectors; `scripts/validate-examples.sh` runs it.
- `mcp/tools.v1.json`: the MCP tool contract, exactly what `tools/list` returns. Decisions and rules: [docs/mcp.md](docs/mcp.md).
- `examples/mcp/v1/<valid|invalid>/<tool>/`: example tool arguments that must (or must not) validate against the tool's `inputSchema`.
- `scripts/check-mcp-tools.py`: checks the MCP tool contract (schemas compile as 2020-12, unique names, annotation hints, the untrusted-data sentence, fields that mirror the OpenAPI document) and its example arguments. CI runs it.
- `examples/openapi/v1/<valid|invalid>/<Schema>/`: example bodies that must (or must not) validate against a schema of the OpenAPI document (today the API token schemas `TokenCreate`, `Token`, `TokenCreated`, `TokenPage`, the session schemas `Me`, `Session`, `SessionPage`, and `AccessEntry`, `AccessList`, `TemplatePreviewRequest`, `TemplatePreview`).
- `scripts/check-openapi-examples.py`: validates those example bodies and the inline token and session examples of the OpenAPI document against their schemas. CI runs it.
- `scripts/check-go-stubs.sh`: generates Go server stubs from the OpenAPI specification with oapi-codegen and compiles them in a throwaway module (nothing is written to the repository). CI runs it too.
- `docs/`: per-field documentation, API conventions and accepted proposals.

When several event types carry the same payload, they share one schema: the three release types `dev.angelia.release.published.v1`, `dev.angelia.release.yanked.v1` and `dev.angelia.release.prerelease.v1` all use `schemas/release/v1.json` for `data`, and `schemas/release/envelope/v1.json` profiles their CloudEvents envelope.

## Event types

| Type | `data` schema | Envelope schema | Docs |
| --- | --- | --- | --- |
| `dev.angelia.release.published.v1`, `dev.angelia.release.yanked.v1`, `dev.angelia.release.prerelease.v1` | [`schemas/release/v1.json`](schemas/release/v1.json) | [`schemas/release/envelope/v1.json`](schemas/release/envelope/v1.json) | [docs/release-event-v1.md](docs/release-event-v1.md) |

All three are **drafts** (see [Versioning](#versioning)). The set of event types is open: new event types can appear in a minor release, and consumers must ignore events whose type they do not know ([docs/release-event-v1.md](docs/release-event-v1.md#event-types-are-an-open-set)).

## REST API

[`openapi/angelia.v1.yaml`](openapi/angelia.v1.yaml) specifies the REST API of an Angelia instance (draft): watches, their known versions, the event log (cursor pull and server-sent events), sinks, write-only stored secrets, API tokens (the token itself is returned once, when it is created), the caller (`/v1/me`), the instance's build version (`/v1/version`), the admin UI's browser sessions and its access list, subscriptions, deliveries with the dead-letter view and replay, plugins, and a template preview. Watches, sinks and subscriptions carry an `ETag` for conditional writes. Its event payload references the release event schemas above. Naming, pagination, errors, auth and versioning: [docs/api.md](docs/api.md).

Lint locally:

```sh
npx --yes @stoplight/spectral-cli@6.17.0 lint --fail-severity=hint openapi/angelia.v1.yaml
```

Validate locally:

```sh
python -m pip install "check-jsonschema==0.38.2"
scripts/validate-examples.sh
```

## MCP tools

[`mcp/tools.v1.json`](mcp/tools.v1.json) is the contract of Angelia's MCP server (draft), the agent surface: the tools `list_watches`, `latest_version`, `events_since`, `add_watch` and `ack_event`, with their input and output schemas and annotations, exactly as `tools/list` returns them. Each tool is a thin layer over the REST API with the caller's token. Decisions, scopes, errors and versioning: [docs/mcp.md](docs/mcp.md).

Check locally (needs check-jsonschema, as above):

```sh
scripts/check-mcp-tools.py
```

## Webhook test vectors

[`webhooks/v1/vectors.json`](webhooks/v1/vectors.json) holds [Standard Webhooks](https://www.standardwebhooks.com/) v1 test vectors shaped like the deliveries of Angelia's webhook sink, so a receiver in any language can check its verification against what Angelia sends. The file is described by [`schemas/webhooks/v1.json`](schemas/webhooks/v1.json) (draft, like the event schemas).

Each case gives the secrets that sign the message, the `webhook-id` (`<event ULID>:<subscription ULID>`), `webhook-timestamp` and `webhook-signature`, the exact body bytes, the receiver's secrets and clock (`now`), and the expected result. The cases cover one secret, three secrets during a rotation (a receiver holding any one of them accepts the message), a template body, a wrong secret, a tampered body, and timestamps exactly at the 5 minute tolerance (accepted, inclusive in both directions) and one second beyond it (rejected with `timestamp`). Bodies are the release events of [`examples/valid/`](examples/valid/release/envelope/v1) in CloudEvents structured mode. Secrets are synthetic: secret N is `whsec_` plus the base64 of the SHA-256 of `angelia-spec/webhooks/v1/secret/N`. Never use them for anything else.

Provenance: generated with a one-off Go program that copies Angelia's Sign (angelia 2f277d6) and checks the Standard Webhooks reference vector; recomputed independently by scripts/check-webhook-vectors.py.

The vectors file is licensed under [CC-BY-4.0](LICENSE-SCHEMAS), like the schemas.

## Versioning

**While the spec repository is at version 0.x, every schema here is a draft: it may still change, including in a breaking way, in any 0.x minor release before spec 1.0, without a new `.v<major>` type.** Breaking changes are listed in the release notes. The `v<major>` suffix names the major version that is frozen at spec 1.0.0; the rules below apply from then on.

Each event type is named `dev.angelia.<type>.v<major>`, and its schema lives at `schemas/<type>/v<major>.json`. The versioning follows SemVer:

- **Additive change** (for example a new optional field, a new value of an open enum, or a **new event type**): minor version bump. The existing `v<major>` schema is extended; a new event type adds its own schemas next to the others. New event types can appear in a minor release. Consumers must ignore events whose type they do not know.

Producers emit only the documented fields and, in v1, no CloudEvents extension attributes. Consumers **must ignore** unknown fields and extension attributes: the schemas accept them (in the envelope, any name matching the CloudEvents extension naming rule `^[a-z0-9]+$`), so that adding an optional field stays a minor change.
- **Breaking change** (removing or renaming a field, changing a type, making an optional field required, removing an enum value, or adding one to a closed enum): major version bump. A new `dev.angelia.<type>.v<major+1>` schema is added, and the change needs an ADR in the core [angelia](https://github.com/angelia-dev/angelia) repository.

Published `v<major>` schemas are not edited in a breaking way.

## Open questions

Proposals [0001](docs/proposals/0001-release-event-v1-fields.md) (release event fields) and [0002](docs/proposals/0002-freeze-spec-v1.md) (the 1.0.0 freeze) were accepted with their recommendation for every question. What is left before or after spec 1.0:

- **`dataschema`, `$id` and problem type URLs.** They stay the `https://github.com/angelia-dev/spec/...` identifiers of today, unless the project registers its own domain before the freeze.
- **Subscription filter on `bump: prerelease`.** The `bump` filter accepts only `major`, `minor` and `patch`, and that set is closed ([docs/api.md](docs/api.md), item 66). If it should ever accept `prerelease`, that has to be decided before 1.0.0.
- **OCI purl.** Until the `oci` source reports manifest digests, its `purl` is versionless with a `tag` qualifier. A minor release may refine it ([purl rules](docs/release-event-v1.md#purl-rules-per-source-kind)).
- **GitLab purl.** A watch whose project is a numeric id has `purl: null` unless the source reports the project path. A minor release may refine it too.
- **Later additive changes.** The `partitionkey` extension attribute (with the NATS, MQTT and Kafka sinks), a `release.unyanked` type, and a `release.advisory` type (PRD F15) are not in v1.

## Licensing

This repository is dual-licensed:

- **Code** (scripts, CI configuration and tooling) is licensed under [Apache-2.0](LICENSE).
- **Schemas, examples and test vectors** (`schemas/`, `examples/`, `webhooks/`, the OpenAPI specification under `openapi/`, and the MCP tool contract under `mcp/`) are also licensed under [CC-BY-4.0](LICENSE-SCHEMAS). You may use them under either license.

The full CC-BY-4.0 legal code is in [LICENSE-SCHEMAS](LICENSE-SCHEMAS). Official text: <https://creativecommons.org/licenses/by/4.0/legalcode>.
