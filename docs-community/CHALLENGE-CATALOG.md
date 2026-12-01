# Challenge catalog client — HU-C7.1-T1

Integration with `tpi-engine-challenge` to validate challenges before publishing resolutions (`CHALLENGE_RESOLUTION` posts).

## Remote Contract

`tpi-engine-challenge` owns the `challenge_id` lifecycle. Calls are made through `tpi-api-gateway` with client credentials.

* **Endpoint:** `GET /api/engine-challenge/challenges/{challengeId}`
* **Gateway base URL:** `${app.gateway-url}`
* **Target audience (`aud`):** `engine-challenge-service`
* **Required catalog scope:** `challenges.catalog.read`
* **Authentication:** `Authorization: Bearer <service_token>` obtained via the shared `ServiceTokenProvider` (authz-starter)

### Response schema (JSON snake_case)

```json
{
  "id": "b3e34b1a-85d8-4a92-93cb-33d31fc3a9b2",
  "status": "PUBLISHED",
  "current_version": 1,
  "type": "PRACTICAL",
  "due_date": "2026-11-01T23:59:59Z"
}
```

* `id`: UUID of the challenge in the engine.
* `status`: `DRAFT` | `PUBLISHED` | `ARCHIVED`.
* `current_version`: version counter (integer).
* `type`: challenge category/type string (e.g. `PRACTICAL`, `THEORETICAL`).
* `due_date`: optional ISO-8601 UTC timestamp. Omitted or `null` if not configured.

> **The community no longer uses `due_date` for resolutions (D18, which replaces D6).** The date at which a challenge stops accepting attempts in a cohort comes from the `tpi-roadmap` opening window (`until`), together with the open-attempts count from `tpi-engine-challenge`; see [INTEGRACIONES.md](INTEGRACIONES.md#ventana-de-apertura-de-desafíos-roadmap). The field is documented here only as part of the engine contract, and the current catalog response may not include it: a 2026-10-18 check found that `GET /challenges/{id}` returns only `id`, `status`, `current_version` and `type`.

## Behavior and Status Mapping

| Engine/Gateway Status | Client Behavior | Return / Exception |
|---|---|---|
| `200 OK` | Deserializes response to `ChallengeSummary` | `Optional.of(challengeSummary)` |
| `404 Not Found` | Challenge does not exist | `Optional.empty()` |
| `5xx Server Error` | Engine or gateway server fault | `CommunityException.serviceUnavailable(..., 30)` (HTTP 503) |
| Timeout / I/O Error | Network or connection failure | `CommunityException.serviceUnavailable(..., 30)` (HTTP 503) |
| Token Failure | Unable to obtain valid service token | `CommunityException.serviceUnavailable(..., 30)` (HTTP 503) |

## In-Memory Cache (Caffeine)

To reduce traffic and latency:
* **Key:** `challengeId` (`UUID`).
* **TTL:** 10 minutes (`expireAfterWrite(10, TimeUnit.MINUTES)`).
* **Maximum size:** 1,000 entries.
* **Negative caching:** Neither `404 Not Found` nor `5xx Server Error` are cached, ensuring immediate consistency when challenges are published or service recovers.

## Classes & Interfaces

* `ChallengeStatus`: Enum with values `DRAFT`, `PUBLISHED`, `ARCHIVED`.
* `ChallengeSummary`: Record with fields `id`, `status`, `currentVersion`, `type`. It ignores unknown JSON fields (`@JsonIgnoreProperties(ignoreUnknown = true)`), so a catalog response that still carries `due_date` is read without error. `dueDate` was removed (D18).
* `ChallengeClientPort`: Port interface exposing `Optional<ChallengeSummary> findChallengeById(UUID challengeId)`.
* `ChallengeClient`: Adapter implementing `ChallengeClientPort` annotated with `@Component`, consuming `RestClient` and `ServiceTokenProvider`.
