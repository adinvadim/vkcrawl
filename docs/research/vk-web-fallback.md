# Authorized VK web fallback coverage

Research date: 2026-07-31

## Decision

Use VK's signed-in website only as a **capability-probed, browser-driven fallback**
after documented API methods. The current first-party frontend proves that the web
client has useful extra surfaces—notably an undocumented community content-tab
method and a stories archive—but it does not provide a stable contract suitable
for a direct HTTP adapter.

The initial implementation should capture same-session JSON responses and
immediately download referenced media while a normal community administrator
navigates the corresponding VK UI. It must not export or persist session
credentials, replay private calls outside the browser, bypass a challenge, or
claim historical completeness from a successful UI crawl.

## What was observed

This research used unauthenticated requests to public first-party VK pages,
developer documentation, `robots.txt`, and current first-party JavaScript
bundles. It did not use a VK account or a managed-community fixture. No access
token, cookie, private response, or challenge solution was obtained.

### Stable, documented facts

- The documented [`stories.get`](https://dev.vk.com/ru/method/stories.get)
  method returns stories currently available to the current user. The documented
  [Stories method index](https://dev.vk.com/ru/method/stories) lists retrieval,
  reply, viewer, statistics, upload, save, and delete methods, but no story
  archive method.
- Normal Content Graph collections already have documented paginated methods:
  [`wall.get`](https://dev.vk.com/ru/method/wall.get) (wall posts, up to 100 per
  call), [`wall.getComments`](https://dev.vk.com/ru/method/wall.getComments)
  (comments and optional thread items, up to 100 comments per call),
  [`photos.getAll`](https://dev.vk.com/ru/method/photos.getAll),
  [`video.get`](https://dev.vk.com/ru/method/video.get),
  [`market.get`](https://dev.vk.com/ru/method/market.get),
  [`board.getTopics`](https://dev.vk.com/ru/method/board.getTopics), and
  [`docs.get`](https://dev.vk.com/ru/method/docs.get). These remain the primary
  source; the website should not replace them merely because it displays the
  same content.
- The developer URL for
  [`groups.getContentForTabs`](https://dev.vk.com/ru/method/groups.getContentForTabs)
  currently returns VK's developer-site 404 page. It is therefore not a
  documented public method even though the web frontend calls it.

### Current, volatile implementation details

These observations come from hashed production assets. They are useful evidence
of current product behavior, not an API promise.

- The public VK page bootstrap currently names `web.api.vk.ru` as its web API
  domain and ships separate application modules for communities, walls, photos,
  video, clips, market, stories, narratives, and a stories archive. See the
  current [VK community page bootstrap](https://vk.ru/team).
- VK's current
  [community frontend bundle](https://st1-47.vk.ru/dist/mobile/group_redesign.10b276ef93294764.js)
  invokes documented methods such as `groups.getById`, `groups.getAddresses`,
  `groups.getMembers`, and `stories.get`, plus the undocumented
  `groups.getContentForTabs`. The bundle contains content-tab UI for photos,
  videos, short videos, narratives, audio, articles, discussions, files,
  market, services, addresses, events, chats, and text live streams. This
  establishes discoverability and preview coverage, not full-history coverage
  for every tab.
- The same community bundle constructs
  `/stories_archive?owner_id=-<community-id>` when a stories archive is present.
  The current
  [stories archive bundle](https://st1-47.vk.ru/dist/mobile/storiesArchive.035866578e3e6978.js)
  renders a virtualized archive grid, loads more content in response to virtual
  scrolling, supports selection, and offers deletion. The backing method,
  cursor shape, page size, archive age limit, and exact role eligibility are not
  exposed by that bundle and were not inferred by probing private calls.
- VK's current
  [web API client bundle](https://st1-47.vk.ru/dist/mobile/b-f33d8851c9cf4e66.5a246b43cf07d726.js)
  sends method requests to `/method/<name>`, includes browser credentials,
  supports a bearer access token (or body token), supplies an API version, and
  implements retry/login/challenge machinery. This is evidence that responses
  are session- and token-bound. It is not permission to copy those credentials
  into a standalone crawler.
- Public page bootstrap data contains direct `vkuserphoto.ru`/VK CDN image URLs.
  Neither the observed frontend nor the cited developer documentation gives a
  durability or expiry guarantee for all media URL classes. Treat every returned
  URL—including story and video locators—as a transient download URL.

## Coverage and risk matrix

| Surface | Authorized web fallback can plausibly add | Confidence | Required handling |
| --- | --- | --- | --- |
| Community metadata and navigation | Fields and tab availability used by the current UI; initial content previews from `groups.getContentForTabs` | High that the surface exists; low that its schema is stable | Capture responses through the browser, preserve raw payloads, derive normalized records separately |
| Posts and comments | The UI can render and lazily load visible posts, replies, attachments, and moderation state | Medium; no authenticated trace was captured | Prefer documented wall methods; use web only for fields/items absent from their responses |
| Stories currently live | Same visible current stories as the signed-in user | High | Prefer `stories.get`; poll before expiry and download media immediately |
| Community stories archive | Archive grid beyond currently live stories | High that UI exists; unknown historical reach and admin-role gate | Browser-only capability probe; scroll until a repeated cursor/end marker; record observed oldest item and termination reason |
| Photos, video, clips, narratives, articles, discussions, files, market, services, addresses, events, chats, text lives, audio | Discovery, tab-specific previews, and possibly content not represented by a public method | High for tab presence, low-to-medium for exhaustive history | Route documented collections to official methods; trace each remaining tab independently and never equate a UI preview with a complete collection |
| Media binaries | Browser responses expose downloadable CDN locators | High for currently rendered media; unknown URL lifetime | Download in the same run, hash bytes, record source URL and retrieval time; never use URL persistence as archive persistence |
| Edits and deletions | Current state and some current moderation affordances; story archive supports deletion | Medium for current state, none for prior state | Detect changes by repeated snapshots; keep versions/tombstones locally. Do not claim recovery of edits/deletions predating the first crawl |
| Hidden, removed, expired, or otherwise unavailable content | Nothing beyond what the ordinary signed-in administrator UI returns | High | Mark unavailable/unknown. Never bypass the UI's authorization result or infer missing bodies from identifiers |

## Authentication and operational boundary

The safe adapter boundary is a browser context in which the owner has signed in
normally. vkcrawl may observe first-party document/fetch/XHR responses generated
by ordinary navigation and scrolling, but should store only content payloads and
non-secret provenance. Cookies, authorization headers, access tokens, request
hashes, and challenge data must be redacted before persistence or logs.

The web adapter must be versioned by observed frontend release/hash and guarded
by schema fixtures. A changed method, response shape, missing end marker, login
redirect, HTTP 401/403/429, challenge page, or unexpected cross-origin host is a
hard capability failure—not a cue to imitate more private client behavior.
VK's first-party [`robots.txt`](https://vk.ru/robots.txt) disallows many wall,
story, media-layer, `act=`, offset, reply, and challenge URL patterns for generic
crawlers. `robots.txt` is not a full legal contract, but it is a clear
operational signal against indiscriminate URL crawling; browser fallback should
stay narrow, owner-initiated, and rate-limited.

## Capability-probe protocol

Before promising a web-only surface, test it against a dedicated managed
community containing known fixtures:

1. Open the corresponding first-party UI as an ordinary administrator and
   capture only same-origin response metadata and redacted payload fixtures.
2. Verify the role gate with owner, administrator, editor, and unauthenticated
   sessions; least privilege wins.
3. Page from newest to oldest until the UI supplies an explicit terminal state.
   Record page/cursor semantics, duplicate behavior, the oldest known fixture
   reached, and whether deleted/expired fixtures appear.
4. Download each media class immediately, then retry its URL after controlled
   delays to measure—not assume—lifetime. Preserve hashes rather than depending
   on the URL.
5. Repeat after editing and deleting fixtures. Confirm what changes in payloads
   and whether any deletion event exists; otherwise deletion detection remains
   snapshot-diff based.
6. Stop on rate limiting, challenge, permission denial, or schema drift. No
   automatic fallback may turn those states into broader probing.

## Unknowns that remain

An authenticated managed-community fixture is required to establish:

- the request method and response schema behind the stories archive;
- archive pagination/cursors, oldest reachable date, page-size limits, and
  whether community owner/admin/editor roles differ;
- whether `groups.getContentForTabs` returns complete collections, bounded
  previews, or cursors for each tab;
- which web-only payloads expose moderation-visible comments, removed items, or
  unpublished/draft content;
- whether story, clip, video, document, and image URL classes have different
  expiry/referer requirements;
- concrete rate limits and challenge thresholds;
- whether the terms applicable to the intended account and deployment permit
  automated browser capture at the proposed cadence.

Until those probes are recorded, the product claim should be: **all content
returned by documented APIs, plus best-effort owner-visible web surfaces with
per-surface completeness evidence**—not “everything visible in VK.”
