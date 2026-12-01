# Publish a question — HU-C2.2-T1

`POST /api/community/forums/{forumId}/posts` publishes a `QUESTION` in an existing
forum. The API uses the shared gateway identity, cohort permission service,
error handler and Flyway schema. Canonical tags are assigned by the service
documented in [TAGS.md](TAGS.md) (HU-C2.2-T2).

## Request

```json
{
  "title": "How does Spring work?",
  "content_markdown": "A **Markdown** question",
  "tags": [" Spring ", "SPRÍNG"],
  "post_type": "QUESTION",
  "content_format": "MARKDOWN"
}
```

- `title`: required, nonblank, 10–255 characters.
- `content_markdown`: required, contains non-whitespace content, at most 30,000
  characters. The stored source is preserved for rendering by the frontend. The
  name is kept for compatibility: the body is written in the format given by
  `content_format` (see [Content format](#content-format)).
- `content_format`: optional, `MARKDOWN` (default when omitted) or `HTML`. Any
  other value is a 422 `validation-failed` on the field `content_format`.
- `tags`: optional, 0–5 raw names before deduplication. Omitting tags or supplying null/empty list creates the question without tags. Every name must be
  nonblank after normalization and fit 50 Unicode code points both before and
  after normalization, matching PostgreSQL's tag column limit.
- `post_type`: required, `QUESTION` or `CHALLENGE_RESOLUTION`. The rules of a challenge resolution
  belong to HU-C7.1.

NUL characters are rejected in titles, Markdown and tag names with field-level
422 errors, before they can reach PostgreSQL text columns.

Author identity comes from the gateway principal. Cohort ownership comes from
the target forum. Additional JSON fields, including client-supplied identity,
cohort, forum, status and counters, do not override these server-controlled values.

## Authorization and write restrictions

The caller must be a person. `CohortPermissionService.resolveRole` gives the
effective role in the forum's cohort; global `ADMIN` and `GESTOR` bypass remote
cohort membership. Any role but `NONE` may publish: `STUDENT` (moderator or
not), `PROFESSOR`, `PROFESSOR_READ_ONLY` or `GESTOR`.

This follows D8's explicit publishing permission for all those cohort roles,
including `PROFESSOR_READ_ONLY`. A global professor role alone does not grant
access to every cohort. An absent or unrecognized membership fails closed.
An upstream lookup failure propagates its error (404 or 503) instead of looking like absence.

Every caller, including global staff, is subject to the forum's archived state
and the community's `READ_ONLY` state. This endpoint operates on already
provisioned forums; forum creation and administration remain in HU-C2.1.

## Response

A successful request returns HTTP **201** and the created representation:

```json
{
  "id": "0f106000-0000-4000-8000-000000000001",
  "forum_id": "0f106000-0000-4000-8000-000000000002",
  "cohort_id": "0f106000-0000-4000-8000-000000000003",
  "author_user_id": "0f106000-0000-4000-8000-000000000004",
  "post_type": "QUESTION",
  "title": "How does Spring work?",
  "content_markdown": "A **Markdown** question",
  "content_format": "MARKDOWN",
  "status": "OPEN",
  "tags": [
    {
      "id": "0f106000-0000-4000-8000-000000000005",
      "name": "spring",
      "normalized_name": "spring",
      "usage_count": 1
    }
  ],
  "score": 0,
  "answers_count": 0,
  "created_at": "2026-10-17T00:00:00Z"
}
```

Tags are canonical, deduplicated and ordered by normalized name. Initial status,
counters, timestamps and the search vector come from the shared schema defaults.

| Status | Condition |
| --- | --- |
| 400 | Malformed JSON or forum UUID |
| 401 | Missing gateway identity |
| 403 | Service identity, nonmember or unrecognized role |
| 404 | Forum does not exist or disappeared before the write |
| 409 `conflict` | Forum is archived |
| 409 `community-read-only` | Community is read-only |
| 422 `validation-failed` | Invalid question fields or unsupported post type |

Validation uses the existing RFC 9457 response with `errors` entries containing
`field` and `message`. Body field paths follow the snake_case JSON contract,
for example `content_markdown`, `post_type` and `tags[0]`. The correlation member
remains `requestId`, following the shared gateway contract.

## Content format

Posts, answers and comments say how their body is written with `content_format`.
The body fields keep their names (`content_markdown` for posts and answers,
`content_text` for comments), so the wire contract only grows by one field.
V22 adds the column with a `CHECK` constraint on each table.

| Content | Values | Default when omitted | Existing rows |
| --- | --- | --- | --- |
| Post (`QUESTION` and `CHALLENGE_RESOLUTION`) and answer | `MARKDOWN`, `HTML` | `MARKDOWN` | `MARKDOWN` |
| Comment | `MARKDOWN` (new and edited), `TEXT` (written before formats) | `MARKDOWN` | `TEXT` |

- **Requests.** `content_format` is accepted on create and edit of posts
  (`POST /forums/{forumId}/posts`, `PATCH /posts/{postId}`), answers
  (`POST /posts/{postId}/answers`, `PATCH /answers/{answerId}`) and comments
  (`POST /posts/{postId}/comments`, `POST /answers/{answerId}/comments`,
  `PATCH /comments/{commentId}`). Posts and answers accept `MARKDOWN|HTML`;
  comments accept only `MARKDOWN`, so `HTML` and `TEXT` on a comment are a 422
  `validation-failed` too.
- **Edits.** Omitting `content_format` on an edit keeps the stored format.
  Sending it changes the format together with the body, so it needs the body
  in the same request: `content_format` without `content_markdown` on
  `PATCH /posts/{postId}` is a 422. Editing a comment written before formats
  turns it into `MARKDOWN`.
- **Responses.** `content_format` comes with the body in the created question,
  the thread (`PostDetailResponse`, each answer and each comment), the answer
  and the comment responses. It is `null` exactly when the body is `null`
  (deleted content, or hidden content the caller may not see).
- **Revisions.** An edit that changes the body or its format keeps the format
  the body had before in `content_revisions.previous_content_format`, returned as
  `previous_content_format` by `GET /cohorts/{cohortId}/content-revisions`
  (`MARKDOWN`, `HTML` or `TEXT`).
- **What the service does not do.** It stores the body as written and never
  sanitizes it: rendering `HTML` with a closed list of tags is the reader's job
  (the frontend). The `search_vector` still indexes the body as stored, so the
  tags of an `HTML` body are indexed as words.
- **Excerpts and mentions** read the format: see [FEED.md](FEED.md) for the feed
  excerpt, the report excerpt in [MODERACION.md](MODERACION.md) and the
  `@agente` rule below.

`@agente` in `HTML` bodies is ignored inside `<pre>` and `<code>` (an unclosed
one runs to the end of the text), as the Markdown code spans and fences are
ignored in `MARKDOWN` bodies. Each side of an edit is read in its own format,
so a mention that was inside a `<pre>` and is now outside it counts as added.
The mention event still carries the text as written, tags included.

## Atomicity and concurrency

Role resolution, including the membership lookup, runs before opening the
database write transaction. The transaction re-reads and holds shared locks on
the forum and community, and rejects archived/read-only state. It then inserts
the post, calls `TagService.assignToPost` in that same transaction and reads the
resulting post and tags before commit.

`QuestionRepository` uses JDBC instead of the existing `PostJpaRepository`
because `TagService.assignToPost` has `MANDATORY` propagation and writes through
JDBC in the same transaction. This makes the inserted post immediately visible
before inserting `post_tags`; using JPA would require an explicit flush first.
Both repositories access the same `posts` table: JPA remains available for the
feed (HU-C2.3) and Lautaro's work (HU-C2.4).

Publication uses transaction-bound JDBC. A late database failure rolls back the post, new tag
rows, associations and increments on existing tags together. Multiple posts
can concurrently reuse a new tag without duplicating it or losing increments.

## Verification and remaining integrations

`QuestionEndpointIT` exercises the authenticated HTTP endpoint with real
PostgreSQL 16 through the existing Testcontainers base. It covers request
boundaries, JSON field errors, identity ownership, membership, archived and
read-only state, changes during membership lookup, late-failure rollback and
concurrent publication. Run the complete checks with `./mvnw verify`.

Frontend Markdown sanitization/rendering belongs to HU-C2.2-T4. Feed listing
belongs to HU-C2.3-T1. Attachments belong to HU-C3.1. These features are not
introduced by this publication endpoint.
