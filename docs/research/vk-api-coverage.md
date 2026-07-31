# VK API coverage for Managed Community archives

Research snapshot: 2026-07-31.

## Decision

The official VK API is a strong baseline for a Living Archive, but it cannot by
itself support an honest “everything in a Managed Community” guarantee.

Use three official credentials, each only where the method documentation allows
it:

1. a Community access token for community events and the currently available
   stories;
2. a service token for public identity, wall, photo, and discussion reads; and
3. a short-lived user token for administrator-only reads, but only after a
   startup capability probe confirms that the application has the required
   scopes.

This distinction matters because a Community token is not a universal
administrator read token. For example, `groups.getById` and `stories.get`
accept it, while `wall.get`, `wall.getComments`, `photos.get`,
`board.getTopics`, `video.get`, `market.get`, `docs.get`, and the wiki-page
methods do not all accept it. Several of the required user scopes are described
by the current method pages as issued only exceptionally through VK support.
[VK access-token overview](https://dev.vk.com/ru/api/access-token/getting-started),
[Community token](https://dev.vk.com/ru/api/access-token/community-token),
[wall.get](https://dev.vk.com/ru/method/wall.get),
[stories.get](https://dev.vk.com/ru/method/stories.get),
[official method schema, pinned](https://github.com/VKCOM/vk-api-schema/tree/333481bd082ad747d4873ef4a77f9247097eeef0)

Consequently, vkcrawl should treat official API coverage as capability-driven,
not infer it from “Managed Community”. An authorized web fallback is necessary
for the product’s desired scope, especially for story archives, complete clips,
audio/podcasts, denied user-token scopes, and objects that disappeared before
they were observed.

## Terminology

VK’s umbrella term in current documentation is **community**
(`сообщество`). Its schema distinguishes community types `group`, `page`, and
`event`; “public page” is therefore a type of Community, not the general name
for the target. This agrees with the project’s domain term **Community**.
[groups.getById](https://dev.vk.com/ru/method/groups.getById),
[official `groups_group_type` schema, pinned](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/groups/objects.json)

## Authentication and operating limits

| Credential | What VK documents | Archival consequence |
| --- | --- | --- |
| Community token | Created only by an administrator, scoped, and non-expiring. It acts as the community or public page. | Best for Community Long Poll/Callback configuration and stories. It does not automatically unlock administrator reads in other sections. |
| User token | Acts as a user, is valid for one hour, and receives the rights granted to the application. Current docs say extended rights can require a verified business profile or individual approval. | Required by settings, videos, catalog, documents, wiki, and several comment APIs. The collector must refresh it and report missing rights as explicit capability gaps. |
| Service token | Acts as the application and is non-expiring. | Useful for public collection of identity, wall posts/comments, photos/albums, discussions, and some other publicly visible data; it cannot expose administrator-only state. |

Sources:
[token types and lifetimes](https://dev.vk.com/ru/api/access-token/getting-started),
[Community-token rights and acquisition](https://dev.vk.com/ru/api/access-token/community-token),
[user-token rights](https://dev.vk.com/ru/api/access-token/user-token).

VK documents baseline limits of 3 requests/second for a user token and 20
requests/second for a Community token. Service-token limits range from 5 to 60
requests/second according to application audience. VK also applies undisclosed
per-method quantitative limits. The crawler therefore needs per-token throttles,
backoff on API errors, and resumable checkpoints; it must not encode one global
requests-per-second constant.
[official API request limits](https://dev.vk.com/ru/api/api-requests#Ограничения)

## Capability matrix

“Managed” below means with ordinary administrator-created credentials, not with
undocumented privileges. “Public” means data visible to a service/user token
without bypassing VK access controls.

| Content Graph area | Official retrieval path | Managed vs Public | Pagination / reach | Important gaps |
| --- | --- | --- | --- | --- |
| Identity, type, profile, counters, cover, contacts, links, addresses | `groups.getById`; `groups.getAddresses` | All three token types can read identity; addresses accept user/service tokens. | `groups.getById` accepts up to 500 communities per call; addresses are offset-paginated. | Returned fields are capability/privacy dependent. The schema exposes `clips_count` and `stories_archive_count`, but counters do not provide enumeration. [method](https://dev.vk.com/ru/method/groups.getById), [schema](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/groups/objects.json) |
| Administrative configuration | `groups.getSettings` | User token; the method is administrator-oriented. | Single current settings object. | No settings-history endpoint. Use `group_change_settings` events after bootstrap, plus periodic snapshots. [method schema](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/groups/methods.json), [event schema](https://dev.vk.com/ru/api/community-events/json-schema) |
| Wall posts and repost chains | `wall.get`, then `wall.getById`; recursively hydrate attachments | User or service token, not Community token. Service access covers the public wall. | Offset pages, at most 100 posts per `wall.get`; no documented time cutoff. | No official post revision-history method. Current post objects may contain `edited`/deletion flags, but the list API does not promise historical revisions or tombstones. Callback/Long Poll has new-post and repost events, but no ordinary published-post edit/delete events. [wall.get](https://dev.vk.com/ru/method/wall.get), [wall methods](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/wall/methods.json), [post schema](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/wall/objects.json), [events](https://dev.vk.com/ru/api/community-events/json-schema) |
| Wall comments and reply threads | `wall.getComments`; pass `comment_id` to fetch a branch | User or service token, not Community token. The current page says the user `wall` scope is exceptional. | Offset pages of at most 100. Inline `thread_items_count` is only a preview; branch retrieval is separate. | Events cover comment create/edit/restore/delete once subscribed, but there is no pre-subscription revision history. [wall.getComments](https://dev.vk.com/ru/method/wall.getComments), [comment schema](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/wall/objects.json), [events](https://dev.vk.com/ru/api/community-events/json-schema) |
| Reactions and polls | Counters embedded in objects; `likes.getList`; `polls.getById` and `polls.getVoters` | Likes accept user/service tokens; poll detail/voters require a user token. | Likes are offset-paginated up to 1,000 IDs per call; voter calls are paginated. | This preserves observed likers/voters, not historical membership of those sets. Events include new public poll votes but not removal/history. [likes methods](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/likes/methods.json), [poll methods](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/polls/methods.json), [events](https://dev.vk.com/ru/api/community-events/json-schema) |
| Photo albums and photos | `photos.getAlbums`, `photos.get` / `photos.getAll`; download URLs from returned photo sizes | User or service token for albums/photos. Photo comments require a user token with exceptional `photos` scope. | `photos.get` pages up to 1,000; `photos.getAll` up to 200; photo comments are paginated. No documented age cutoff. | No official photo revision history. Events cover new photos and comment mutations, not a complete photo edit/delete lifecycle. Original bytes are only as complete as the URLs/sizes VK returns. [photos.getAlbums](https://dev.vk.com/ru/method/photos.getAlbums), [photos.get](https://dev.vk.com/ru/method/photos.get), [photos.getComments](https://dev.vk.com/ru/method/photos.getComments), [photo schema](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/photos/objects.json) |
| Videos, live videos, albums, comments | `video.get`, `video.getAlbums`, `video.getComments`; returned metadata includes images/player and, where authorized, media-file data | User token with `video` scope, currently documented as exceptional. | Video list pages up to 200; albums up to 100; comments up to 100. `video.get` explicitly omits hidden videos. | Ordinary Community/service tokens are not documented for these reads. No revision history; events cover new videos and comment mutations, not a complete video edit/delete lifecycle. [video.get](https://dev.vk.com/ru/method/video.get), [video.getAlbums](https://dev.vk.com/ru/method/video.getAlbums), [video.getComments](https://dev.vk.com/ru/method/video.getComments), [video schema](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/video/objects.json) |
| Clips | `video.search` exposes an `owner_id` and `filters=short`; clip attachments use the video object | User token with exceptional `video` scope. | Search exposes only the first 500 videos even with offsets. | VK documents no dedicated “list every Community clip” method. Whether `video.get` includes every clip is not specified. Complete clip coverage is therefore **unverified**, not supported. [video.search](https://dev.vk.com/ru/method/video.search), [attachment schema](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/wall/objects.json) |
| Discussions | `board.getTopics`, `board.getComments` | User or service token; closed/private communities additionally require access. | Topics/comments page to 100; explicit comment ordering. | Comment create/edit/restore/delete events exist, but topic edit/delete history is not documented. [board.getTopics](https://dev.vk.com/ru/method/board.getTopics), [board.getComments](https://dev.vk.com/ru/method/board.getComments), [events](https://dev.vk.com/ru/api/community-events/json-schema) |
| Wiki pages | `pages.getTitles`, `pages.get`, `pages.getHistory`, `pages.getVersion` | User token with exceptional `pages` scope. | Title enumeration has no documented pagination. Unusually, VK explicitly exposes all old page versions. | This is the only reviewed content family with a documented revision-history API. Deletion history is still not promised. [pages.getTitles](https://dev.vk.com/ru/method/pages.getTitles), [pages.getHistory](https://dev.vk.com/ru/method/pages.getHistory), [page methods](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/pages/methods.json) |
| Products/services, collections, variants, comments | `market.get`, `market.getAlbums`, `market.getComments`; request `need_variants=1`, `extended=1`, and `with_disabled=1` | User token with exceptional `market` scope. | Items page to 200; collections/comments are paginated; date filters select by update date. | Disabled products can be included, which is useful, but there is no item revision history and Community events cover comment mutations/orders, not the complete item create/edit/delete lifecycle. “Services” are not separately enumerated in the official schema and require live validation. [market.get](https://dev.vk.com/ru/method/market.get), [market.getAlbums](https://dev.vk.com/ru/method/market.getAlbums), [market.getComments](https://dev.vk.com/ru/method/market.getComments), [events](https://dev.vk.com/ru/api/community-events/json-schema) |
| Documents | `docs.get` and returned document URLs | User token with exceptional `docs` scope. | Hard documented ceiling: at most 2,000 documents, maximum offset 1,999. | Cannot claim completeness above the ceiling; no history/deletion feed. [docs.get](https://dev.vk.com/ru/method/docs.get), [document schema](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/docs/objects.json) |
| Stories, replies, viewers, stats | `stories.get`, `stories.getById`, `stories.getReplies`, `stories.getViewers`, `stories.getStats` | Community token with `stories` rights, or specially entitled user token. | `stories.get` has no cursor/count parameters and returns stories currently available to the caller. `getById` requires known IDs. | `getById` documents error 1600 once a story has expired. Although Community metadata exposes `stories_archive_count`, no archive-enumeration method exists in the official schema. Community events contain no story event. Official-only collection must therefore poll active stories frequently and still cannot bootstrap old stories. [stories.get](https://dev.vk.com/ru/method/stories.get), [stories.getById](https://dev.vk.com/ru/method/stories.getById), [stories methods](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/stories/methods.json), [events](https://dev.vk.com/ru/api/community-events/json-schema) |
| Audio and podcasts | Audio metadata can occur in wall attachments; the reviewed official schema has audio objects but no audio-list methods, and only a podcast search method. | No documented Community archive enumeration path. | Not applicable. | Complete owned-audio/podcast retrieval is a **documented schema absence** at this snapshot; direct media download rights are also not established. [schema root](https://github.com/VKCOM/vk-api-schema/tree/333481bd082ad747d4873ef4a77f9247097eeef0), [audio objects](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/audio/objects.json), [podcast methods](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/podcasts/methods.json) |
| Members and managers | `groups.getMembers`; manager changes arrive as `group_officers_edit` | User, Community, or service token. Administrator/moderator context allows additional ordering/filter behavior. | Up to 1,000 members per page. | Archive only the public/minimum profile projection allowed by the product’s privacy boundary; this is not permission to collect hidden personal data. [groups method schema](https://github.com/VKCOM/vk-api-schema/blob/333481bd082ad747d4873ef4a77f9247097eeef0/groups/methods.json), [events](https://dev.vk.com/ru/api/community-events/json-schema) |

## Incremental sync and deletion semantics

Managed Communities can use either Callback API or Bots Long Poll API. VK says
Callback sends selected event notifications immediately, while Bots Long Poll
keeps a server-side queue and returns events after a caller-supplied timestamp.
The two mechanisms use the same Community-event object structure.
[Callback API](https://dev.vk.com/ru/api/callback/getting-started),
[Bots Long Poll](https://dev.vk.com/ru/api/bots-long-poll/getting-started),
[event catalog](https://dev.vk.com/ru/api/community-events/json-schema)

The event catalog is valuable but not a change-data-capture log. It includes new
photos/audio/videos; new wall posts/reposts/scheduled posts; create/edit/restore/
delete events for wall, photo, video, board, and market comments; public poll
votes; membership/manager changes; and selected Community settings/photo
changes. The exhaustive catalog does **not** list events for stories, ordinary
published wall-post edits/deletes, wiki revisions, or the complete
create/edit/delete lifecycle of photos, videos, and products. That absence is an
inference from VK’s stated complete event list, not a claim about undocumented
internal behavior.
[official complete event catalog](https://dev.vk.com/ru/api/community-events/json-schema)

Bots Long Poll explicitly reports failure modes where event history is stale,
partly lost, or lost entirely, and where a key must be regenerated. Callback
delivery can also be suspended after repeated failed acknowledgements. Therefore
events should only trigger targeted refreshes; periodic authoritative scans and
snapshot comparison remain mandatory.
[Bots Long Poll failure codes](https://dev.vk.com/ru/api/bots-long-poll/getting-started#Ошибки),
[Callback delivery/retries](https://dev.vk.com/ru/api/callback/getting-started)

For most object families, official APIs return present state, not prior
revisions. vkcrawl can preserve an edit only if it observes more than one
version. It can create a deletion tombstone only after an event or after a
previously archived object disappears on a later scan; disappearance must be
labelled “not retrievable” until the crawler can distinguish deletion from a
privacy/access change. Content deleted before the first crawl is not recoverable
through the reviewed official APIs. Wiki pages are the notable exception because
VK documents old-version retrieval.

## Required product implications

1. Run an explicit capability probe during setup and store its results alongside
   the archive. Distinguish `available`, `permission_denied`,
   `unsupported_by_official_api`, and `not_yet_verified`; never silently turn an
   API denial into an empty collection.
2. Bootstrap with paginated snapshots, then combine Community events with
   periodic reconciliation. Store raw API responses, retrieval time, API
   version, credential class (never the token), and source method.
3. Fetch binary media immediately from URLs returned by VK and retain the source
   metadata. Returned URLs and available renditions are not an API-wide promise
   of the original upload.
4. Poll stories on a short cadence from the moment the Community token is
   connected. Mark the pre-connection story archive as an official-API gap.
5. Treat clips, audio/podcasts, denied exceptional scopes, hard result ceilings,
   and unobserved deletions as planned authorized-web fallback territory.
6. Define “complete” as all objects retrievable through enabled capabilities plus
   all changes observed after collection starts, with a machine-readable coverage
   report. The official API cannot justify a stronger claim.

## Verification status and unknowns

This review used current first-party pages from `dev.vk.com` and the official
`VKCOM/vk-api-schema` at commit
[`333481bd`](https://github.com/VKCOM/vk-api-schema/commit/333481bd082ad747d4873ef4a77f9247097eeef0)
(public API schema 5.199). No production Community token or user token was
available, so permission behavior was not probed against a live Managed
Community. Before implementation is considered ready, a controlled fixture
Community should verify:

- exactly which exceptional user scopes VK grants to this application;
- whether `video.get` enumerates clips or only ordinary videos;
- how market “services” are represented;
- whether any story archive is exposed to an administrator outside the
  documented API;
- media URL lifetime and the highest rendition returned for each object type;
- how list methods represent objects deleted or privacy-changed between scans.

Until then those points are explicitly unverified gaps, not assumed
capabilities.
