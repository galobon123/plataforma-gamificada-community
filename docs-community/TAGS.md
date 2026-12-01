# Cohort tags — HU-C2.2-T2 / Taiga #9600

Tags belong to a cohort. Initial post assignment and autocomplete use the same
normalization: canonical Unicode decomposition, removal of combining accents,
lowercase with `Locale.ROOT`, trimming, and replacement of consecutive Unicode
whitespace with one hyphen. Punctuation remains meaningful: `C++` becomes `c++`
and `C#` becomes `c#`. `Spring`, ` SPRÍNG ` and `spring` reuse one tag.

Both `name` and `normalized_name` store the canonical name. This keeps display
names deterministic when concurrent requests propose different spellings.

## Autocomplete API

`GET /api/community/cohorts/{cohortId}/tags?q=SPRÍNG`

The optional `q` is a **prefix**, normalized by the same rules as a new tag.
For example, `spring` matches `spring` and `spring-boot`, but not `java-spring`.
Omitting `q`, or providing only whitespace, lists the most popular tags.
SQL wildcard characters `%`, `_` and the escape character `!` are literal input.
Nonblank input must fit the 50-character limit before and after normalization.

The response is a JSON array, including an empty array when nothing matches:

```json
[
  {
    "id": "0f106000-0000-4000-8000-000000000001",
    "name": "spring-boot",
    "normalized_name": "spring-boot",
    "usage_count": 7
  }
]
```

Results contain only the requested cohort's tags, ordered by `usage_count DESC`
and then `normalized_name ASC`, with a hard limit of 20. Without `q` (the popular
tags), tags with `usage_count = 0` are omitted; with `q` they are still suggested
so a post can reuse them. Gateway user identity
is required. Global `ADMIN` and `GESTOR` can read every cohort; other callers
must have a role other than `NONE` in the requested cohort, resolved by
`CohortPermissionService.resolveRole`. A global professor role alone grants no
access.
`PROFESSOR_READ_ONLY` cohort members may read, including archived communities.

Errors use the existing RFC 9457 handler and correlation ID contract:

| Status | Condition |
| --- | --- |
| 401 | Missing user/service identity |
| 403 | Service caller, missing membership or unrecognized cohort role |
| 404 | Authorized caller requests a cohort unknown to `tpi-course` (a known cohort is provisioned on demand) |
| 422 | Invalid nonblank query, including a normalized-empty name |

The membership port returns an empty result for absent membership, which this
endpoint denies; upstream lookup failures propagate their error (404 or 503).

## Integration with question creation (#9599)

`TagService.assignToPost(UUID postId, List<String> rawNames)` performs initial
assignment. The calling post service must authorize the user and forum, start
the post-creation transaction, persist the post, and call tag assignment before
committing. **Flush a JPA-created post first** (`saveAndFlush` or `flush`), because
tag persistence uses JDBC on the same datasource and transaction.

Assignment uses `Propagation.MANDATORY`: calling without the outer transaction
fails, preventing tags and post creation from committing independently. The
post's cohort and author come from its persisted row. The method locks that
post and holds a shared community lock until commit, rejecting missing or
deleted posts with 404 and `READ_ONLY` communities with 409
`community-read-only`.

Submit zero to five raw names (optional). Each name must be nonblank and at most 50 Unicode
code points before and after normalization, matching PostgreSQL `VARCHAR(50)`.
The raw count is checked before deduplication. Canonical duplicates are removed
and remaining names acquired in a stable order to avoid multi-tag deadlocks.

For each canonical name, assignment:

1. Runs `INSERT ... ON CONFLICT (cohort_id, normalized_name) DO NOTHING`.
2. Reads the tag in a separate SQL statement, so a concurrent committed insert
   is visible under the normal PostgreSQL `READ COMMITTED` isolation level.
3. Inserts the `post_tags` association with `ON CONFLICT DO NOTHING`.
4. Atomically increments `usage_count` only if that association was inserted.

`usage_count` counts the live posts of the tag: not soft deleted and not
`HIDDEN` (HU-C6.2-T15). Hiding a post releases one use of each of its tags and
restoring it counts them again (`ContentHiddenStateService`); deleting a hidden
post releases nothing, because it was not counted. While a post is hidden, adding
or removing one of its tags changes the links but not the counter. Flyway V10
recounts the existing rows with that definition.

Retrying the same assignment does not duplicate associations or counts. A
failed outer transaction rolls back the post, new tags, associations and counter
increments together. Tag replacement, removal and moderation are separate
operations and require their own counter handling; this method assigns initial
tags rather than replacing an existing set.

The existing Flyway V1 already provides both uniqueness constraints and the
cohort/usage index. This task adds no migration or schema fork.

## Verification

Run `./mvnw verify` with Java 21 and Docker available. The existing shared
integration-test base starts real PostgreSQL 16 through Testcontainers.

`TagNormalizerTest` covers normalization, Unicode whitespace, punctuation,
empty inputs and locale independence. `TagEndpointIT` covers actual persisted
assignment, deduplication, retry counts, cohort isolation, transaction rollback,
validation, read-only communities, prefix filtering, literal wildcards,
ordering/limit, authenticated HTTP access, role checks and concurrent posts.
The concurrency cases create two independent post transactions that acquire
the same new tag, including reversed multi-tag input order.
