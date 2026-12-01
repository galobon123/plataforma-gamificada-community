# Cohort forums — HU-C2.1-T1 / Taiga #9596

Official forums group the questions of a cohort community. Every cohort member
lists them; only teachers and admins create, edit and reorder them (D8, "Crear foros").
A forum that holds questions is archived, never deleted; only a forum without
live posts can be deleted (for example one created by mistake, or one whose
questions were all deleted).
Archived forums stay listed and readable, but are read-only for participation:
see "What archived means" below.

## API

### List

`GET /api/community/cohorts/{cohortId}/forums`

Returns every forum of the cohort as a JSON array, archived ones included, so
the selector can mark them. Order: `display_order ASC`, then `title ASC`
(database collation), then `id` to break full ties. There is no pagination: a
cohort holds at most 50 forums (see "Limits"), so the list stays small and complete,
which the selector and the reorder need. A community without forums returns `[]`.

### Create

`POST /api/community/cohorts/{cohortId}/forums`

```json
{ "title": "Consultas generales", "description": "Dudas de cursado", "display_order": 1 }
```

| Field | Rule |
| --- | --- |
| `title` | Required, 1 to 150 characters, some non-whitespace content, no NUL |
| `description` | Optional; at most 400 characters; blank is stored as `null`; no NUL |
| `display_order` | Optional integer, `>= 0`; when absent the forum goes after the last one (highest `display_order` of the cohort plus one, archived forums included; `0` in a cohort without forums) |

Responds `201` with the created forum, or `409` `forum-limit-reached` when the cohort
already has 50 forums (see "Limits"). `is_official` is always `true` and
`created_by_user_id` is the gateway user.

### Edit, archive and restore

`PATCH /api/community/forums/{forumId}`

```json
{ "title": "Consultas", "description": "", "display_order": 2, "is_archived": true }
```

Every field is optional. An absent or `null` field keeps its current value, so
`{}` changes nothing. A blank `description` clears it. Present fields follow the
same rules as in creation (`description` up to 400 characters). `is_archived: true` archives the forum and
`is_archived: false` restores it. Responds `200` with the updated forum.

### Reorder

`PUT /api/community/cohorts/{cohortId}/forums/order`

```json
{ "forum_ids": ["0f106000-0000-4000-8000-000000000002", "0f106000-0000-4000-8000-000000000001"] }
```

Sets the order of the whole list in one atomic write: the forum at index `i`
gets `display_order = i`, so the result is always `0..n-1` without gaps or ties.
Responds `200` with every forum of the cohort in the new order (same shape as
the list). The front sends the full list after a drag and drop.

| Field | Rule |
| --- | --- |
| `forum_ids` | Required, non-empty list of UUIDs. It must be exactly the set of forum ids of the cohort, archived ones included: no duplicates, none missing, none from another cohort or unknown |

Anything else answers `422` `validation-failed` and nothing is written (a
partial list would leave the omitted forums with stale positions). The caller
needs the same role and permission as POST and PATCH (`community.forum.write`);
there is no new permission code. Only `display_order` changes: titles,
descriptions and the archived flag are untouched. `PATCH` with `display_order`
keeps working as before and does not renumber the other forums.

A forum created at the same time as a reorder serializes with it on the community
row (the create holds it exclusively, see "Concurrency"). Either the create commits
first (the reorder then answers `422` because its list is incomplete and the client
reloads and retries) or it runs after the reorder and goes after the last position
the reorder wrote, so the two never tie.

### Delete

`DELETE /api/community/forums/{forumId}`

Responds `204` with no body when the forum has no live post. Archived forums can
be deleted too. Soft-deleted posts (`is_deleted`) do not count; hidden posts do,
since they are still content a moderator can restore. A forum with at least one
live post answers `409` `conflict` and nothing changes; archive it instead. The
caller needs the same role and permission as PATCH (`community.forum.write`).

The delete is logical: it sets `forums.deleted_at` and keeps the row.
`posts.forum_id` is `ON DELETE CASCADE`, so removing the row would erase the
soft-deleted posts with their answers, comments and edit history, and leave
reports and audit entries pointing at nothing. A deleted forum leaves every
read and write: it is not listed, does not count for the limit, is not part
of a reorder, and `PATCH`, `DELETE` and publishing in it answer `404` `not-found`.

### Representation

```json
{
  "id": "0f106000-0000-4000-8000-000000000001",
  "cohort_id": "7d2c5e1a-9b3f-4c8d-a1e2-3f4b5c6d7e8f",
  "title": "Consultas generales",
  "description": "Dudas de cursado",
  "display_order": 1,
  "is_official": true,
  "is_archived": false,
  "created_by_user_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "created_at": "2026-10-17T15:00:00Z"
}
```

## Limits

| Limit | Value | Where it is enforced |
| --- | --- | --- |
| Forums per cohort | 50, archived ones included | `POST` answers `409` `forum-limit-reached` |
| `description` length | 400 characters | `POST` and `PATCH` answer `422` `validation-failed` with field `description` |

The constants live in one place each: `ForumService.MAX_FORUMS_PER_COHORT` and
`CreateForumRequest.MAX_DESCRIPTION_LENGTH`.

**Forums per cohort.** Every forum of the cohort that is not deleted counts,
archived or not. Archiving does not free a slot; deleting does.
Restoring an archived forum and reordering never change the count, so they are
never refused for this reason. The `409` problem has its own type, not the generic
`conflict` (which the front maps to "the forum still has posts"), with the code
`COMMUNITY_FORUM_LIMIT_REACHED` and the limit in `params.max`:

```json
{
  "type": "https://tpi.utn.frc/errors/forum-limit-reached",
  "status": 409,
  "code": "COMMUNITY_FORUM_LIMIT_REACHED",
  "params": { "max": 50 }
}
```


The check applies with and without `display_order`. A cohort that already has
more than 50 forums from before the limit keeps and lists all of them; it just
cannot create more until it is back under 50.

**Why no pagination.** `GET .../forums` feeds the forum selector and
`PUT .../forums/order` needs the complete list, archived forums included, to send
every id back. A page of forums would break both, so the list stays complete and
the limit keeps it small (at most 50 items).

**Description length.** 400 characters is the limit of the front-end form. It is
counted in Java `String.length()` (UTF-16 units), like the browser does, and is
not a database constraint (`forums.description` is `TEXT`). Descriptions already
stored with more than 400 characters are not migrated: they are still listed, and
a `PATCH` that does not send `description` (or sends `null`) keeps working and
leaves it untouched. Only a `PATCH` that sends a longer `description` is refused.

## Permissions

| Caller | List | Create, edit and reorder |
| --- | :---: | :---: |
| Global `ADMIN` or `GESTOR` in `X-User-Roles` (no membership lookup) | ✅ | ✅ |
| Cohort `PROFESSOR` or `GESTOR` | ✅ | ✅ |
| Cohort `PROFESSOR_READ_ONLY` | ✅ | ❌ |
| Cohort `STUDENT`, student moderators included | ✅ | ❌ |
| No or unrecognized cohort role, a global professor role alone, a service | ❌ | ❌ |

The effective role comes from `CohortPermissionService.resolveRole`: listing
needs `CommunityRole.hasAccess()`, creating, editing and reordering
`CommunityRole.isStaffOrAdmin()`. A missing membership resolves to `NONE` and yields 403; an upstream
failure propagates its error (404 or 503) instead of looking like no membership. The check lives in
one method, `ForumService.requireRole`.

## Errors

RFC 9457 problems with the shared handler and correlation id contract.

| Status | Type | Condition |
| --- | --- | --- |
| 400 | `bad-request` | Malformed JSON or a value of the wrong type |
| 401 | `not-authenticated` | Missing gateway identity |
| 403 | `access-denied` | Role not allowed, as in the table above |
| 404 | `not-found` | Unknown or deleted forum (PATCH, DELETE); cohort without a community row (POST, PUT order); cohort unknown to `tpi-course` (GET) |
| 409 | `community-read-only` | POST, PUT order, PATCH or DELETE in a `READ_ONLY` community; GET keeps working |
| 409 | `conflict` | DELETE of a forum that still has a live post (not soft-deleted; hidden ones count) |
| 409 | `forum-limit-reached` | POST in a cohort that already has 50 forums, archived ones included; `code` `COMMUNITY_FORUM_LIMIT_REACHED`, `params.max` = 50 |
| 422 | `validation-failed` | Invalid field, listed in `errors` (a `description` over 400 characters is `VALIDATION_TOO_LONG` with `params.max` 400); `forum_ids` that is not exactly the set of forums of the cohort (PUT order) |

Body validation runs first. Then PATCH and DELETE resolve the forum's cohort,
then the role is checked, and only then the community state. DELETE checks for
posts last, after locking the forum row.

## What archived means

An archived forum keeps its threads visible, but nobody can add to or change
them. Every participation write on a thread of an archived forum answers
`409` with its own type `forum-archived` and code `COMMUNITY_FORUM_ARCHIVED`,
so the front does not confuse it with the generic `conflict` of a locked post:

- publish a question or a challenge resolution;
- create, edit and delete an answer; accept and unaccept an answer;
- create, edit and delete a comment, on a post or on an answer;
- vote on a post or an answer, including removing the vote;
- edit and delete the post itself (title, content and tags), by its author or by staff;
- upload and delete an attachment.

Staff moderation stays allowed: hide and restore content, open and close a
thread, feature, mark duplicates, resolve reports and validate as a teacher;
filing a report is allowed too. Reading is never affected.

The community `READ_ONLY` check keeps priority: when both apply, the caller
gets the community error. The archived check runs inside the write transaction
and holds the forum row `FOR SHARE`, so it serializes with `PATCH
/forums/{forumId}`, which locks the row `FOR UPDATE` when it archives.

`GET /api/community/posts/{postId}` returns `forum_archived` (boolean) so the
front can hide the participation actions of the thread.

## Cohort without a community row

`forums.cohort_id` references `cohort_communities(cohort_id)`, and that row needs
`course_base_id` and `name`, which only `tpi-course` knows. Creating it on demand
is HU-C1.1-T3 (lazy creation on `GET /cohorts/{cohortId}`). `GET` provisions the row on demand, like the
tag autocomplete; `POST` answers 404 `not-found`. Without the
check, the insert would fail on the foreign key and surface as a 500.

## Concurrency

- The role resolution, which may call `tpi-course`, runs before the database
  transaction opens.
- PUT order, PATCH and DELETE hold the community row `FOR SHARE` until commit, so
  archiving the cohort waits for an in-flight forum write, as tag assignment does.
- POST holds the community row `FOR NO KEY UPDATE` instead (exclusive among forum
  writes, still compatible with the `FOR KEY SHARE` of foreign-key checks), then
  counts the forums of the cohort and inserts. With a shared lock two creates at 49
  forums could both read 49 and both insert the 51st; the exclusive lock makes them
  wait for each other, so the second one counts what the first committed. A
  concurrent DELETE, reorder or archiving waits for the create as well.
- PUT order locks every forum row of the cohort `FOR UPDATE` (ordered by id) after the
  community, validates the set against those rows and writes the positions in a
  single batch, so two concurrent reorders or a reorder and a PATCH serialize.
- PATCH locks the forum row `FOR UPDATE` before merging the present fields, so
  two teachers editing different fields cannot overwrite each other.
- DELETE holds the community `FOR SHARE` and the forum `FOR UPDATE`, then looks
  for live posts. Publishing a question holds the forum row `FOR SHARE` (the
  archived check above) and only finds forums whose `deleted_at` is null, so a
  question being published either commits first (and the check sees it,
  answering 409) or waits for the delete and then answers 404.

Rejecting questions in an archived forum (409) belongs to question
publication, HU-C2.2-T1, and is tested there. The rest of the participation
writes are rejected by their own services with `CommunityException.forumArchived()`.

## Verification

Run `./mvnw verify` with Java 21 and Docker available. `ForumEndpointIT` runs
against PostgreSQL 16 through Testcontainers and the real HTTP filters. It
covers creation and defaults, ordering with archived forums and cohort
isolation, partial edits, archiving and restoring, every role in the table
above, 404 for unknown forums and unprovisioned cohorts, 409 for read-only
communities, and validation boundaries (title of 0, 150 and 151 characters,
blank or NUL titles, negative `display_order`), plus deleting empty forums and
refusing those with posts (soft-deleted and hidden included), and reordering (roles,
incomplete, duplicated and foreign id sets, archived forums, persistence, and creation
without `display_order` appending at the end), plus the limits: the 51st forum answering 409
`forum-limit-reached` (archived forums counted, with and without `display_order`), a delete freeing a
slot, the limit being per cohort, two concurrent creates at 49 forums letting exactly one in, and a
`description` of 400 and 401 characters in POST and PATCH.
