# Proposal 0002: freeze spec v1 (schemas, OpenAPI, MCP tools)

- **Status:** Accepted (2026-12-31), with the recommended answer to every question; see [the answers](#answers)
- **Date:** 2026-12-31
- **Story:** angelia-dev/spec#4 (Human-led), part of the epic angelia-dev/angelia#25 (Spec v1 and 1.0 release)
- **Sources read:** spec `main` at `9b09695` (spec 0.18.0): `schemas/`, `openapi/angelia.v1.yaml`, `mcp/tools.v1.json`, `webhooks/`, `docs/`, README. Core repository `main` at `637d9f7`: `AGENTS.md`, `api/README.md` (vendored contract), ADR 0004, ADR 0012, ADR 0045.

This proposal fills in spec#4, whose issue text is still an outline (`needs-spec`). It says what "spec 1.0.0" freezes, reviews every public field against that freeze, and writes the stability promise and the deprecation policy. **It changes no schema, OpenAPI or MCP field.** Each change it recommends is listed in section 8 as a follow-up PR.

## 1. Summary

- Spec 1.0.0 freezes four artifacts under one SemVer version: the v1 event envelope and the release event `data` schema, the REST API `/v1` (`openapi/angelia.v1.yaml`), the MCP tool contract `mcp/tools.v1.json`, and the format of the webhook test vectors. From 1.0.0 on, a breaking change to any of them needs a new major version (`.v2` type, `/v2`, `tools.v2.json`) and an ADR in the core repository. This is what the README's Versioning section already says will happen "at spec 1.0.0".
- The review found the event contract ready, with **three decisions that must be taken before the freeze**, because changing them later would be breaking:
  1. the `dataschema` / `$id` URLs (Q1): `dataschema` is a `const` in the envelope;
  2. whether the closed `enum`s in API responses are open to new values (Q3);
  3. whether response objects with `additionalProperties: false` may gain keys (Q4).
- One semantic question is still open in the core repository: the cooldown start rule in ADR 0012 §6, which is still `Proposed` (Q5). It changes the value of `cooldown_satisfied_at`, not the schema. The meaning of a frozen field should be settled before the freeze.
- The spec repository has **never been tagged or released**: there are no git tags and no GitHub releases, and `info.version` is the only version. The core vendors the contract by commit (`api/README.md`). Spec 1.0.0 needs a release process (Q11).
- Some docs are stale and should be fixed before the freeze (section 6).

## 2. What spec 1.0.0 freezes

| Artifact | File | Frozen at 1.0.0 | Not frozen (may change in any release) |
| --- | --- | --- | --- |
| Event envelope v1 | `schemas/release/envelope/v1.json` | attribute names, required set, types, patterns, `const` values, the open event-type set and its rules | descriptions (wording only, not meaning), `examples` |
| Release event `data` v1 | `schemas/release/v1.json` | field names, required set, nullability, types, patterns, `enum` of `bump`, the "always present, null not omitted" rule, the open sets `source`, `scheme`, `notes.format` | descriptions, documented known values of open sets (they can grow) |
| REST API `/v1` | `openapi/angelia.v1.yaml` | paths, methods, operation ids, parameters, request and response schemas, status codes, scopes, problem type slugs, `ETag` / `If-Match` behaviour, pagination and cursor semantics | descriptions, examples, `info.version` (follows the spec release) |
| MCP tools v1 | `mcp/tools.v1.json` | tool names, input and output schemas, annotation hints, the untrusted-data sentence | descriptions (except that sentence) |
| Webhook test vectors | `schemas/webhooks/v1.json`, `webhooks/v1/vectors.json` | the shape of a case (schema) and the signing rules the existing cases check | new cases may be added |

Not part of the contract: `examples/`, `scripts/`, CI, and the prose of `docs/` where it only explains. Where `docs/release-event-v1.md` states a rule that the schema cannot express (rules that depend on the type, the purl construction per source kind, the byte limit of `notes.body`), that rule **is** part of the contract.

## 3. Event envelope: attribute by attribute

| Attribute | Today | Verdict |
| --- | --- | --- |
| `specversion` | `const "1.0"` | Freeze. |
| `type` | pattern `^dev\.angelia\.[a-z0-9]+(\.[a-z0-9]+)*\.v[0-9]+$`, open set, three release types with `if`/`then` rules | Freeze. The open set (spec 0.16.0) is what makes `release.advisory`, `release.unyanked` and future types additive. |
| `source` | `angelia://<instance>/watches/<ULID>` | Freeze. The core implements `instance.name` (`internal/config`). |
| `id` | ULID, upper case | Freeze. |
| `subject` | release types: `<source kind>:<package>@<version>`; other types: non-empty string | Freeze. |
| `time` | UTC, `Z`, at most milliseconds | Freeze. |
| `datacontenttype` | `const "application/json"` | Freeze. |
| `dataschema` | release types: `const "https://github.com/angelia-dev/spec/schemas/release/v1.json"` | **Decide before freezing (Q1).** This is a `const`, so changing the URL after 1.0.0 is breaking for any consumer that validates envelopes. |
| `data` | validated against `schemas/release/v1.json` when `dataschema` names it | Freeze. |
| extension attributes | `patternProperties` `^[a-z0-9]{1,20}$`, everything else refused (`additionalProperties: false`) | **Question (Q6)**: an intermediary that adds a name of 21 or more characters makes the event invalid. Widening the pattern later is additive, so this does not block the freeze. |

## 4. Release event `data`: field by field

All 17 top-level fields are required, and "always present, `null` when there is no value" holds for every one of them. Proposal 0001 settled the names, and no rename is proposed here.

| Field | Type | Verdict |
| --- | --- | --- |
| `source` | open token | Freeze. The known values have grown since 0001 (`go-proxy`, `maven`, `http-json`, `http-regex`) with no schema change, so the open set works. |
| `package` | string, not blank | Freeze. The form per source kind is in the description; new kinds document theirs. |
| `version` | string | Freeze. |
| `normalized_version` | string | Freeze. |
| `previous_version` | string or null | Freeze. |
| `scheme` | open token | Freeze. |
| `bump` | `enum` major, minor, patch, prerelease, other, null | Freeze as a **closed** enum. A new value means `v2`. The values are complete for a two-version comparison. |
| `backport` | boolean | Freeze. |
| `prerelease` | boolean | Freeze. |
| `yanked` | boolean | Freeze. |
| `published_at` | timestamp or null | Freeze. |
| `detected_at` | timestamp | Freeze. |
| `cooldown_satisfied_at` | timestamp or null | Freeze the shape. **The meaning depends on Q5.** |
| `urls.release`, `urls.changelog`, `urls.artifact`, `urls.repository` | URL or null, every key present | Freeze. A new key would be additive for readers, but under "every key always present" it would be absent from older stored events. That is already the documented rule for fields added in a minor release. |
| `notes` | object or null: `format` (open token), `body` (at most 16384 bytes, enforced by producers), `truncated` | Freeze with the 16384-byte limit (Q7). `notes` is now filled by github-release and gitlab-release, and by pypi and npm through the declared repository (core ADR 0045). The README's "no source fills notes yet" is stale. |
| `watch.id` | ULID | Freeze. |
| `watch.name` | string or null | Freeze. |
| `watch.labels` | object of string to string, at most 32 entries | Freeze as an object (Q8). |
| `purl` | string or null | Freeze the shape. **Question (Q9)** on its value for `oci` (versionless today) and for GitLab numeric ids (null today). |

Rules from `docs/release-event-v1.md` that become part of the contract: which type is emitted when, what `prerelease`, `yanked` and `cooldown_satisfied_at` hold per type, the purl rules per source kind, and the matcher mapping.

## 5. REST API `/v1` and MCP tools v1

### 5.1 What was reviewed

The review covered 30 paths, 42 operations and 82 component schemas (`info.version` 0.18.0), and the 5 MCP tools (`ack_event`, `add_watch`, `events_since`, `latest_version`, `list_watches`). It checked the things that would be breaking after a freeze: enums, closed objects, required lists, ids and cursors, problem types, and scopes. It did not re-review every description. The conventions in `docs/api.md` (snake_case, names as keys, split write and response schemas, `ETag`, `Angelia-Change`, cursors, problem details, item 1 to item 63) are consistent with the document, and the Spectral ruleset enforces most of them.

### 5.2 Closed enums in responses (Q3)

`docs/api.md` → Versioning calls "new enum values in open sets" additive, but the OpenAPI document never says which enums are open. Every one of these is a closed JSON Schema `enum` that a server can **return**:

| Schema | Values | Likely to grow? |
| --- | --- | --- |
| `DeliveryStatus` | pending, in_flight, delivered, dead | yes (for example `held`, `cancelled`) |
| `TokenScope` (also `Problem.required_scope`) | read, write, admin | possible |
| `UiRole` | viewer, editor, admin | possible |
| `ManagedBy` | api, file | possible (`operator`, `helm`) |
| `PluginInterface` | source, sink | yes (`notifier`, `enricher`) |
| `PluginHost.origin` | manifest, operator | possible |
| `Me.kind` | token, session | possible (OIDC client credentials) |
| `SecretReferrer.resource`, `AdoptedObject.kind` | sink, watch, subscription | yes, if a resource type is added |
| `ShortEventType` | release.published, release.yanked, release.prerelease | yes; already declared additive (api.md item 61) |

Typed clients generated from the spec (oapi-codegen, openapi-generator) fail or misbehave on an enum value they do not know. Either these enums are declared open before 1.0.0, or each new value means `/v2`.

Request-only enums (`PrereleaseMode`, `ConsumerStart`, `TemplatePreviewRequest.sample`, `ReplayRequest.status`, `GithubDispatchSinkConfig.mode`, `MqttSinkConfig.qos`, `ShoutrrrSinkConfig.service`, `Bump` in filters) can only widen, which is additive. They need nothing.

### 5.3 Closed objects that also appear in responses (Q4)

`WatchPolicy`, `SubscriptionFilter`, `SubscriptionPolicy`, `ConsumerFilter` and every `*SinkConfig` have `additionalProperties: false`, which is right for requests: unknown keys are errors. They are also the schemas of `Watch.policy`, `Subscription.filter`, `Subscription.policy`, `Consumer.filter` and `Sink.config` **in responses**. A new optional policy key is meant to be additive, but a client that validates responses against the 1.0.0 document would reject it.

### 5.4 Things checked and found fine

- Ids are ULIDs everywhere, names follow `Name`, and timestamps follow one `Timestamp` schema.
- Cursors: `seq` cursors, `next_after`, `410 cursor-expired` with `oldest_seq`, and opaque `NextCursor` for lists.
- Problem types are slugs with a documented section each. New slugs are additive (api.md → Versioning).
- MCP: the versioning rules of `docs/mcp.md` already cover the freeze, including the `ack_event` exception.
- Secrets: write-only `value` and `value_base64`, and `TokenCreated.token` read-only and returned once. These are linted.

## 6. Stale text to fix before the freeze

| Where | What | Fix |
| --- | --- | --- |
| README → Open questions → `notes.body` | "No source fills `notes` yet" | Four sources fill it (github-release, gitlab-release, and pypi and npm through ADR 0045). Settle the limit (Q7) and drop the item. |
| README → Open questions → Cooldown basis | "still pending" | True, but it should be closed before 1.0 (Q5). |
| README → Status | "pre-alpha / Phase 0. Nothing here is usable yet." | Core v0.3.0 ships this contract. Say "0.x draft, frozen at 1.0.0". |
| README → Follow-ups in the core repo | `instance.name`, architecture.md §4, #106, #112 | Check each against the core and remove the items that are done (`instance.name` is implemented). |
| `.github/pull_request_template.md` | asks for `Graft-Agent`, `Graft-Model`, `Graft-Task` trailers | Graft was removed from the org (core #320). Drop the line; this belongs with the cloud thread's Graft cleanup. |
| Every schema `title` and `description` | "draft, pre-1.0", "DRAFT: while the spec repository is at version 0.x ..." | Replace these in the 1.0.0 release PR (section 8, PR 4). That is the only change to the schema files in that PR, and it touches descriptions only. |

## 7. Open questions

Each question gives the options, then a recommendation.

### Answers

The maintainer accepted the recommendation of every question on 2026-12-31.

| Question | Answer |
| --- | --- |
| Q1, `dataschema` and `$id` URLs | (c), a project domain, if the domain of angelia-dev/angelia#37 is registered before the freeze; otherwise (a), keep today's URLs. No domain is registered today, so (a) applies until that changes. |
| Q2, problem type URIs | Follow Q1: kept as they are under (a). |
| Q3, closed enums in responses | (a): declared open with `x-angelia-open-enum`, documented and linted. |
| Q4, closed objects in responses | (a) now; (b) when a 1.x minor release next touches these schemas. |
| Q5, cooldown start | (a): core ADR 0012 accepted as written (angelia-dev/angelia#328). |
| Q6, extension attribute names | (b): widened to `^[a-z0-9]+$`. |
| Q7, `notes.body` limit | (a): frozen at 16384 bytes. |
| Q8, `watch.labels` shape | Frozen as an object of string to string. |
| Q9, `purl` refinements | (a): allowed in a minor release. |
| Q10, versions | One SemVer for everything. |
| Q11, releases | (a): every spec release is tagged, starting with `v0.18.0`. |
| Q12, deprecation window | (a): at least 12 months or two core minor releases, whichever is longer. |

### Options and recommendations

**Q1. `dataschema` and `$id` URLs.** Today it is `https://github.com/angelia-dev/spec/schemas/release/v1.json`: an identifier that is not fetchable. It is a `const` in the envelope, so it cannot change after 1.0.0 without `v2`.

- (a) Keep it forever as a non-fetchable identifier. No work, but consumers can never fetch the schema from `dataschema`.
- (b) A raw GitHub URL with the tag, `https://raw.githubusercontent.com/angelia-dev/spec/v1.0.0/schemas/release/v1.json`. It is fetchable, but the URL carries a release, so each minor release either changes the `const` (breaking) or keeps pointing to 1.0.0 (stale).
- (c) A domain the project owns, with a major-only path, for example `https://schemas.angelia.dev/release/v1.json`, served by GitHub Pages from the latest 1.x tag. It is fetchable and stable, but it needs the domain (core #37) and a Pages setup, and the domain must be kept for good.

**Recommendation: (c) if the domain from #37 is registered before the freeze, otherwise (a).** Do not take (b). Whichever is chosen, apply it to every `$id` (`schemas/**`), the envelope `const`s and the problem type base (Q2) in one PR before the freeze.

**Q2. Problem type URIs.** `https://github.com/angelia-dev/spec/blob/main/docs/api.md#problem-<slug>`. Clients compare them as strings, so they are as frozen as `dataschema`.

- (a) Keep them.
- (b) Move them to the Q1 base (`https://schemas.angelia.dev/problems/<slug>` or similar).

**Recommendation: follow Q1.** Keep them with (a), and move them if Q1 picks (c).

**Q3. Closed enums in responses (section 5.2).**

- (a) Declare them open: in `docs/api.md` → Versioning, add "clients must accept enum values they do not know in responses". Mark each such enum with `x-angelia-open-enum: true`, and lint the marker with Spectral (any `enum` in a response schema needs the marker or an explicit `x-angelia-open-enum: false`).
- (b) Keep them closed and frozen: any new value means `/v2`.
- (c) Turn them into patterns with a documented list of known values, as the event schema does for `source`.

**Recommendation: (a)**, with `false` for `Bump` and the request-only enums. It keeps typed clients usable (the enum still documents the values) and makes the rule checkable. (c) loses that documentation, and (b) would force `/v2` over a new delivery status.

**Q4. Closed objects in responses (section 5.3).**

- (a) A documented rule: `additionalProperties: false` is a request rule. Clients must not reject unknown keys in responses, and a new optional key in these objects is additive.
- (b) Split the schemas: closed `*Write` variants for requests and open variants for responses.
- (c) Freeze the key sets: a new policy key or sink config key means `/v2`.

**Recommendation: (a) now, (b) when a 1.x minor release next touches these schemas.** (a) costs one paragraph and matches how generated Go and TypeScript clients decode. (c) would block new sink options, which arrive often (spec 0.11.0 to 0.14.0 added four sink configs).

**Q5. Cooldown start (core ADR 0012 §6, still `Proposed`).** `cooldown_satisfied_at` = start + cooldown, where the start is `published_at` for registry-dated kinds (pypi, npm, crates, github-release) when that is not after `detected_at`, and `detected_at` otherwise.

- (a) Accept ADR 0012 as written before the freeze. The docs already describe this rule.
- (b) Always use `detected_at`. This is safer against a forged publish date, but holds versions longer.

**Recommendation: (a).** The kinds where `published_at` can be forged (github-tag, oci) already use `detected_at`. Accepting the ADR is a core decision and belongs with the ADR work the cloud thread is doing. This proposal only needs it to be settled before 1.0.0.

**Q6. Names of extension attributes.** Today `^[a-z0-9]{1,20}$`, with every other attribute refused. CloudEvents only *recommends* at most 20 characters.

- (a) Keep it.
- (b) Widen it to `^[a-z0-9]+$`.

**Recommendation: (b)**, in the pre-freeze PR. Widening is additive, so it could also wait, but it costs nothing now and avoids rejecting events from tracing intermediaries.

**Q7. `notes.body` limit.** 16384 bytes of UTF-8, enforced by producers.

- (a) Freeze it at 16384.
- (b) Raise it (for example to 65536) before the freeze.

**Recommendation: (a).** Notes are cut at a character boundary with `truncated`, and the full text is linked. A larger limit makes webhook and MQTT bodies bigger for every subscriber. Raising the limit later would be breaking for consumers that size buffers by it, so it is decided here.

**Q8. `watch.labels` shape.** **Recommendation: freeze it as an object of string to string.** No array-based consumer has asked for anything else, and the subscription filter and the watch file use the same shape.

**Q9. `purl` values that may improve.** `oci` purls are versionless with a `tag` qualifier until the source reports digests, and GitLab numeric-id watches have `purl: null`.

- (a) Allow these to become more precise in a minor release (a versionless purl gains a digest version, or a null becomes a value), documented as "a value refinement, not a breaking change". Consumers must not rely on `purl` being null or versionless.
- (b) Freeze today's values.

**Recommendation: (a)**, written into `docs/release-event-v1.md` → purl rules.

**Q10. One version for everything.** **Recommendation: keep a single SemVer** for the event schemas, the REST API, MCP and the vectors, as today. `info.version` stays equal to the spec release. Separate versions would multiply the compatibility matrix for a single-binary product.

**Q11. Release mechanics.** The repository has no tags.

- (a) From now on, tag every spec release (`vX.Y.Z`) with a GitHub release whose notes list breaking and additive changes, as the README already promises. Tag `v0.18.0` on `9b09695` now. Publish `v1.0.0-rc.1`, let the core vendor it in a core release candidate, then publish `v1.0.0`. The core's `api/README.md` references tags instead of commits, and a core CI check verifies that the vendored files are byte-identical to the tagged ones.
- (b) Keep versioning by commit.

**Recommendation: (a).** Tagging and releases are maintainer actions (Human-only). The core CI check is a story for an agent in the core.

**Q12. Deprecation window.** See the policy in section 9.3.

- (a) At least 12 months, or two core minor releases, whichever is longer.
- (b) At least 6 months.
- (c) No fixed window, announced per case.

**Recommendation: (a).** Self-hosted users upgrade slowly, and a release event bus sits in CI/CD paths where a silent break is costly.

## 8. Follow-up PRs

1. **Spec, pre-freeze (Human-led, contract change):** Q1 and Q2 URLs, Q3 `x-angelia-open-enum` markers and Spectral rule, Q4 and Q9 rules in the docs, Q6 pattern, stale text of section 6. Spec 0.20.0 (0.19.0 was taken by #35 in the meantime).
2. **Core:** settle ADR 0012 (Q5). Add a CI check that the vendored contract matches a spec tag (Q11).
3. **Maintainer:** tag `v0.18.0`, `v0.19.0`, then `v0.20.0`. Register the domain and set up Pages if Q1 is (c).
4. **Spec 1.0.0-rc.1:** drop "draft" from the titles and descriptions, write the README → Versioning and Stability text from section 9, and add `docs/deprecations.md` (empty table). Vendor it into a core RC and run the core's contract tests and the agent example (#82) against it.
5. **Spec 1.0.0:** tag it, then close spec#4. The core's v1.0 release decision is #103.

## 9. Proposed stability promise and deprecation policy

This is the text for the README → Versioning section in PR 4 of section 8.

### 9.1 What the version number means

Spec `X.Y.Z` follows SemVer for the whole contract of section 2:

- **Patch** `Z`: descriptions, examples, docs, new webhook vector cases. No rule changes.
- **Minor** `Y`: additive changes only. These are new event types; new optional fields, which older stored events do not have; new known values of open sets; new values of enums marked open; new operations, optional parameters and response fields; new problem types; new MCP tools and optional inputs; and new keys in closed request objects.
- **Major** `X`: any other change, through a new `.v<X>` event type, `/v<X>` path or `tools.v<X>.json`, served next to the old one for the deprecation window, and an ADR in the core repository.

### 9.2 What producers and consumers may rely on

- An event emitted under `.v1` validates against every later 1.x release of the v1 schemas.
- A request that is valid under 1.x stays valid and keeps its meaning under every later 1.x release.
- Consumers must ignore unknown fields, unknown extension attributes, unknown event types, unknown values of open sets and enums marked open, and unknown keys in response objects (Q3, Q4).
- A field's documented meaning does not change within a major version. Rewording that clarifies is allowed; rewording that changes behaviour is a major change.

### 9.3 Deprecation

- Something to be removed in the next major version is first **deprecated** in a minor release: `deprecated: true` in OpenAPI and JSON Schema, "Deprecated since X.Y, replaced by ..." in its description, and a row in `docs/deprecations.md`.
- A deprecated REST operation answers with `Deprecation` (RFC 9745) and, once a removal date is set, `Sunset` (RFC 8594) headers.
- A deprecated thing keeps working for at least 12 months or two core minor releases, whichever is longer, counted from the first core release that serves its replacement.
- A deprecated event type keeps being emitted next to its successor for that window, and a subscription filter can choose either.
- Security fixes are the only exception: a change needed to close a vulnerability may skip the window, with an advisory and an ADR.
