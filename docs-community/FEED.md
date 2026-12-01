# Cohort feed and search — HU-C2.3-T1, T2 and T4

`GET /api/community/cohorts/{cohortId}/posts` lists the posts of a cohort that
the caller may see, by tab, forum and tag, with optional Spanish full-text
search and pagination. Search is the same query with `q`, so the feed and the
search share one WHERE clause and one visibility rule.

## Parameters

| Parameter | Default | Rules |
| --- | --- | --- |
| `forum_id` | — | UUID of a forum of the cohort |
| `tab` | `recent` | `popular`, `recent`, `unanswered`, `answered`, `featured` or `resolutions` (lowercase) |
| `tag` | — | Normalized like a new tag ([TAGS.md](TAGS.md)): `SPRÍNG` filters by `spring`. At most 50 characters |
| `q` | — | Spanish full-text query, at most 200 characters. Blank means no text filter. The last word also matches as a prefix (see [Search](#search)) |
| `page` | `0` | `>= 0` |
| `size` | `20` | `1..50` |
| `author_scope` | — | Only `students` (lowercase). Keeps the posts whose stored author role is `STUDENT`, `STUDENT_MODERATOR` or empty (posts that predate the role), and leaves out `ADMIN`, `GESTOR`, `PROFESSOR` and `PROFESSOR_READ_ONLY`. Absent lists every author. See [Author scope](#author-scope) |

Every invalid parameter, including a malformed `forum_id` or `page`, returns
**422** `validation-failed` with the parameter in `errors[].field`.

## Author scope

`posts.author_role` stores the role the author held in the cohort when publishing (V17). `author_scope=students` adds `(author_role IS NULL OR author_role IN ('STUDENT', 'STUDENT_MODERATOR'))` to the one WHERE clause, so `items`, `total` and the locked-resolution count all agree. Posts published before V17 have no role (it cannot be rebuilt) and are kept. The front uses it in the "help a classmate" block: `?tab=unanswered&author_scope=students` hides teacher questions there while the "unanswered" tab of the feed still lists them.

## Response

```json
{
  "items": [
    {
      "id": "0f106000-0000-4000-8000-000000000001",
      "forum_id": "0f106000-0000-4000-8000-000000000002",
      "post_type": "QUESTION",
      "title": "Excepción en el controlador",
      "status": "OPEN",
      "excerpt": "Armé un ejemplo chico con tres tablas para mostrar dónde se multiplicaban las filas. Lo comparto porque nos tuvo un buen rato…",
      "author": {
        "user_id": "0f106000-0000-4000-8000-000000000003",
        "display_name": "Ana María López",
        "avatar_url": "https://storage.example/users-avatars/0f106000-...?X-Amz-Expires=3600&X-Amz-Signature=..."
      },
      "tags": [
        { "id": "0f106000-0000-4000-8000-000000000004", "name": "spring",
          "normalized_name": "spring", "usage_count": 7 }
      ],
      "score": 3,
      "answers_count": 1,
      "is_featured": false,
      "has_accepted_answer": true,
      "is_teacher_validated": false,
      "my_vote": 0,
      "created_at": "2026-10-17T12:00:00Z",
      "attachments": [
        { "id": "0f106000-0000-4000-8000-000000000005", "filename": "diagrama.png",
          "file_size": 48213,
          "preview_url": "https://storage.example/community-attachments/attachments/...?X-Amz-Expires=3600&X-Amz-Signature=..." },
        { "id": "0f106000-0000-4000-8000-000000000006", "filename": "enunciado.pdf",
          "file_size": 120400, "preview_url": null }
      ]
    }
  ],
  "page": 0,
  "size": 20,
  "total": 1
}
```

- `my_vote`: current user's vote on the post, `1` if upvoted, `-1` if downvoted, `0` if none. Always present (same meaning as in `PostDetailResponse`).
- `total` counts every visible post that matches the filters, not only the page.
- `author.display_name` and `author.avatar_url` come from `tpi-users`
  (HU-C5.1-T1, HU-C5.2-T1): every author of the page in **one**
  `POST /api/users/profile/mini/by-ids` call when they are all active, made
  after the snapshot transaction commits, and only for authors missing from the
  cache. Values: `first_names last_names` for an `ACTIVE` account,
  `Usuario desconocido` when users does not know the id, `Usuario desactivado`
  for any other status, and `Usuario` when users-service fails (the feed still
  answers 200). `avatar_url` is a presigned URL valid for one hour, or `null`
  (no avatar, not an active account, or the batch is not available and only the
  names were resolved). Details in
  [INTEGRACIONES.md](INTEGRACIONES.md#autores-en-los-listados-hu-c51-t1-y-hu-c52-t1).
- `has_accepted_answer` ignores an accepted answer that was soft-deleted.
- `is_teacher_validated` is `true` while a teacher seal is set on the post
  (`POST /posts/{postId}/validation`) and `false` otherwise, for questions and
  challenge resolutions alike; it goes back to `false` after
  `DELETE /posts/{postId}/validation`. It does not change the order, the filters
  or who sees the post.
- `excerpt` is the first **200 characters** of the post body as **plain text**,
  or `null` (issue #140). The Markdown is stripped: headings, emphasis
  (`*`, `_`, `~~`), inline code (the text stays, the backticks do not), code
  blocks and images (dropped entirely), links (the link text stays, the URL
  does not), quotes, list markers and tables. Line breaks and repeated spaces
  collapse into a single space. Longer text is cut at the last space before the
  limit and ends with `…`. It is `null` when the clean text is empty (a body that is only a code block or an image).
  It is never HTML: the front renders it as text. The feed reads only a bounded
  `left(content_markdown, 1000)` prefix per post (and its `content_format`), so
  the full body never reaches the listing and no extra query per item is added.
  For a post written in `HTML` the tags are removed before the cut instead of
  the Markdown rules: `script` and `style` elements and comments are dropped
  with their content, the other tags become a space, a tag cut by the 1000
  characters prefix is dropped, and the basic entities (`&amp;`, `&lt;`, `&gt;`,
  `&quot;`, `&nbsp;`, numeric ones) are decoded. `*`, `_` and `#` in an `HTML`
  body stay as typed. `MARKDOWN` posts are unchanged.
- The tags of the whole page come from one query (no N+1).
- `attachments`: the post's files, oldest first (`created_at`, then `id`), `[]`
  when it has none (never `null`). The whole page comes from one
  `post_id IN (...)` query, like the tags. `preview_url` is a presigned GET
  valid for one hour, always as a download (`<img>` ignores that), only for images (`png`, `jpg`, decided by
  the filename extension, case-insensitive, never by `content_type`); it is
  `null` for any other file, which the front shows as a chip and downloads with
  `GET /attachments/{id}/download-url`. Signing is local (no network call) and
  the page is already filtered by visibility.

## Order

1. Inside a forum (`forum_id` present), featured posts first.
2. With `q`, relevance: `ts_rank(search_vector, query)` descending, where `query` is the query described under [Search](#search). Titles weigh
   more than bodies (weights A and B of `search_vector`).
3. The tab: `popular` by `score` descending; every tab then by `created_at`
   descending. `unanswered` (`answers_count = 0`), `answered`
   (`answers_count > 0`), `featured` and `resolutions`
   (`post_type = CHALLENGE_RESOLUTION`) are filters.
4. The post id, so pages are stable.

## Visibility

| Viewer | HIDDEN posts | Soft-deleted posts |
| --- | --- | --- |
| Student (also the author of the hidden post) | Never | Never |
| Student moderator (current assignment) | Never | Never |
| PROFESSOR, PROFESSOR_READ_ONLY, GESTOR, global ADMIN or GESTOR | Never | Never |

- A `HIDDEN` post leaves every listing and every tab for everybody (HU-C6.2-T15):
  it does not show up in «Novedades» (`recent`), «Más valoradas» (`popular`), the
  other tabs or the search, and it does not count in the trending tags
  (`tags.usage_count`, see [TAGS.md](TAGS.md)). Teachers and student moderators
  reach it from the moderation tray or by its thread.

- A soft-deleted post leaves every listing, but its thread
  (`GET /posts/{postId}`) still exists, as the soft-delete rule requires.
- The thread (`GET /posts/{postId}`) of a `HIDDEN` post is readable — marked by
  `status` — only by the current student moderators and the teachers
  (`PROFESSOR_READ_ONLY` included: every *read* row of the D8 matrix is allowed
  for that role), and answers 404 for everybody else, its author included
  (HU-C6.2-T15). Inside the thread, a hidden answer or comment exposes its text to its
  author, the moderators and the teachers, and `null` to the rest while keeping
  `is_hidden = true` (HU-C6.2-T5).
- Resolutions: see "Resolution visibility (D18)" below.

## Search

`q` becomes `websearch_to_tsquery('spanish', q)`, so quotes, `or` and `-` work
and no input causes a syntax error. It combines with `forum_id`, `tag`, `tab`
and the visibility rule.

### Prefix on the last word (search-as-you-type, #113)

The **last word** of `q` also matches as a prefix, so `transac` finds
"Transacciones" while the user is still typing. The text filter is:

```sql
search_vector @@ (
    websearch_to_tsquery('spanish', :q)
    || (websearch_to_tsquery('spanish', :head) && to_tsquery('spanish', :prefix)))
```

`:head` is the text before the last word and `:prefix` is the last word followed by
`:*`, both bound parameters. The first operand is the previous query, so a search
returns **the same posts or more, never fewer**.

- `spring arra` finds posts with "spring" and a word starting with "arra". Earlier words
  are not prefixes (`spri arra` finds nothing).
- Matching is on the Spanish stem, as before: the typed prefix is stemmed
  (`compila` is `compil`) and accents and case are ignored (`TRANSACCIÓN` works).
  A prefix longer than the stem of the indexed word may still match because it is
  stemmed too (`controlad` finds "controlador"). A stopword as last word (`de`) adds nothing.
- No prefix is added when the last word is excluded (`spring -secu`), inside or closing a
  quoted phrase (`"spring boo"`), or compound (`foo-bar`, `it's`). An `or` before the last
  word makes it an alternative: `security or transac` is "security" **or** a word starting with "transac".
- The last word is reduced to letters and digits (Unicode, accents kept), so `& | ! : * ( ) '`
  never reach the `tsquery` parser. The service strips the query, so a trailing space does not end
  the word: the last word is always a prefix.

The `search_vector` of V1 is enough for accents: the Spanish Snowball stemmer
removes acute accents, so `excepcion`, `EXCEPCIÓN` and `excepciones` all find
"Excepción en el controlador". Known limits, accepted for the MVP: `ñ` and `ü`
are not folded (`año` is not `ano`), an unaccented stopword such as `tambien`
is searched as a word, and a query made only of stopwords matches nothing.

The text filter uses the GIN index `idx_posts_search` (bitmap AND with
`idx_posts_cohort_forum`), with and without the prefix part; the `EXPLAIN` is in the pull request.

## Authorization

Same contract as tags: a gateway user is required and
`CohortPermissionService.resolveRole` gives the effective role (global `ADMIN`
and `GESTOR` skip the membership lookup). Any role but `NONE` may read; `NONE`
(no membership, an unrecognized role or a failed lookup) gets 403. An
authorized caller gets 404 when the community is not provisioned.

`FeedService.resolveViewer` is the only place that maps that role to a
`PostViewer`: `teacher` for `ADMIN`, `GESTOR`, `PROFESSOR` and
`PROFESSOR_READ_ONLY`. It maps them one by
one because `CommunityRole.isStaffOrAdmin()` leaves out `PROFESSOR_READ_ONLY`.

## Resolution visibility (D18)

`posts/repositories/PostVisibilitySql` holds the **only** visibility predicate:

- `PREDICATE` = `HIDDEN_RULE AND RESOLUTION_RULE`, as SQL over the alias `p`.
- `bind(params, viewer)` adds its `viewer_*` parameters.
- `FeedRepository` ANDs it into the single WHERE of the feed and the search.

`RESOLUTION_RULE` makes a `CHALLENGE_RESOLUTION` visible when **any** of these holds
(ARQUITECTURA §8, D18, which replaced D6):

| Condition | SQL |
| --- | --- |
| 1. The viewer is a teacher or admin (`PostViewer.teacher`) | `:viewer_is_teacher` |
| 2. The viewer is the author | `p.author_user_id = :viewer_id` |
| 3. Read-only community | `EXISTS (SELECT 1 FROM cohort_communities cc WHERE cc.cohort_id = p.cohort_id AND cc.status = 'READ_ONLY')` |
| 4. Challenge released in the cohort | `EXISTS (SELECT 1 FROM challenge_releases cr WHERE cr.cohort_id = p.cohort_id AND cr.challenge_id = p.challenge_id)` |

A student moderator gets **no** bypass: before D18 the thread let moderators see every
resolution.

The query only **reads** `challenge_releases`; it never calls Roadmap or Engine. Those rows
are written by `ChallengeReleaseService` (Roadmap window `until` already past and Engine
`open-count` of 0 for the challenge, fail-closed, cached per pair). Because SQL cannot make
that call, `FeedService` runs `ChallengeReleaseService.evaluateAll` **before** the query,
outside any transaction, for the challenges of the cohort that still have unreleased
resolutions (`FeedRepository.unreleasedResolutionChallenges`; skipped for teachers, who see
everything), and isolates failures per challenge, so later releases are still evaluated. Until
Roadmap #269 is deployed that evaluation always fails closed, so students see resolutions
only once the cohort is archived. `challenge_closures` no longer takes part in viewing: it
only enables publishing. Neither the catalog `due_date` nor `ATTEMPT_EXPIRED` is used.

`FeedPageResponse` adds, in the `resolutions` tab only (absent otherwise):

- `locked_count`: resolutions that match the other filters but that the viewer cannot see
  yet (`FeedRepository.lockedResolutions`, using `PostVisibilitySql.LOCKED_RESOLUTION`).
- `unlocks_at`: the Roadmap window `until` (an estimate), only when the locked resolutions
  belong to a single challenge and `until` is in the future.

New parameters go in `bind`, prefixed `viewer_` to avoid clashes with the enclosing query.

Do not:

- add a second resolution filter in `FeedRepository` or in `FeedService`;
- filter in Java after the query: `total` and the pages would be wrong;
- copy the rule. The thread and the attachment download apply the same conditions in Java
  through `PostVisibilityService`, which asks `ChallengeReleaseService.isReleased` for the
  release. The two places change together.

`FeedEndpointIT` and `PostVisibilityServiceTest` pin these conditions.
