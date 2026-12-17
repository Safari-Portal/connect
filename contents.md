# Contents

Content pages are the Content Library's write-ups — a property, an area, an activity, an
"About us" page and so on. An itinerary event points at one through its `content_id`. Use this
endpoint to find that id and to keep a mapping between the services in your system and the
pages in Safari Portal.

This is a **read-only** API: pages can be listed and retrieved one at a time. A page's body
(sections, media) is not part of it yet.

All endpoints are nested under `/acc/{account_id}/`. The `{account_id}` must be an account you
are an agent member of; an account you are not a member of returns `404`, and a token bound to
a different account returns `403`.

## Which pages are listed

The pages the account's itinerary builder offers when an event is attached to a page:

- the account's own pages;
- Safari Portal pages that have been approved;
- pages another agency shared with the account.

Each of them published, active, not deleted and listed in the Content Library. Every listed
page is accepted as an event's `content_id` (an accommodation event takes a `property` page
only).

## The content object

```json
{
  "id": "cp_JyBWvJHP2tfL",
  "kind": "property",
  "name": "Angama Mara",
  "handle": "angama_mara"
}
```

### Content object fields

| Field    | Type   | Description                                                              |
| -------- | ------ | ------------------------------------------------------------------------ |
| `id`     | string | The page's SQID (`cp_…`) — what an itinerary event takes as `content_id` |
| `kind`   | string | `property`, `area`, `activity`, `miscellaneous`, `about_us`, `about_safari` or `pre_travel_info` |
| `name`   | string | Page name as shown in the Content Library                                |
| `handle` | string | The page's handle                                                        |

## Scopes

| Scope           | Endpoints |
| --------------- | --------- |
| `contents:read` | List, Retrieve |

The Content Library is not part of a file, so `files:read` does not open it: an integration
that reads it asks for `contents:read` too. An app registered before this scope
shipped has to add it first — see [Scopes](authentication.md#scopes).

## Endpoints

| Method | Path                         | Scope           | Description        |
| ------ | ---------------------------- | --------------- | ------------------ |
| `GET`  | `/acc/{account_id}/contents` | `contents:read` | List content pages |
| `GET`  | `/acc/{account_id}/contents/{id}` | `contents:read` | Retrieve a content page |

## List content pages

```
GET /acc/{account_id}/contents
```

Requires `contents:read`. Paginated (see [Pagination](README.md#pagination)).

| Query param | Type    | Description |
| ----------- | ------- | ----------- |
| `q`         | string  | Optional. Every word must start a word of the page's name, handle, tags, area or country: `masai mar` finds "Masai Mara", `asai` does not. |
| `kind`      | string  | Optional. One page kind from the list above. Any other value returns `400`; an empty value is the same as leaving it out. |
| `source`    | string  | Optional. `own`, `safari_portal` or `shared` — where the pages come from (the legacy `only_my` / `only_sp`). Any other value returns `400`; an empty value is the same as leaving it out. |
| `page`      | integer | Optional. 1-based page number. |
| `limit`     | integer | Optional. Page size, up to 100. |

Results are ordered by match: an exact name first, then names starting with `q`, then names
containing it, then by name. Without `q` they are ordered by name.

```bash
curl "https://connect.safariportal.dev/acc/{account_id}/contents?q=angama&kind=property" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": [
    { "id": "cp_JyBWvJHP2tfL", "kind": "property", "name": "Angama Mara", "handle": "angama_mara" }
  ],
  "meta": {
    "total_count": 1,
    "total_pages": 1,
    "current_page": 1,
    "current_count": 1,
    "next_page": null,
    "prev_page": null,
    "first_page": true,
    "last_page": true,
    "out_of_range": false
  }
}
```

See [Errors](README.md#errors) in the README for the shared error envelope.

| Status | Meaning                                         |
| ------ | ----------------------------------------------- |
| `200`  | Success                                         |
| `400`  | `kind` or `source` is not one of its values     |
| `403`  | The token lacks the `contents:read` scope, or the account has no Content Library |
| `404`  | The account does not exist or you are not an agent member of it |

## Retrieve a content page

```
GET /acc/{account_id}/contents/{id}
```

Requires `contents:read`. Returns one page the account's Content Library lists: every page
the list returns, plus library pages that have not been published yet. Those are the account's
own drafts and pages another agency shared before publishing them; neither is a valid
`content_id` until it is published, and another agency's has a `null` `location`. Any other id,
a numeric one included, returns `404`.

```bash
curl "https://connect.safariportal.dev/acc/{account_id}/contents/cp_JyBWvJHP2tfL" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": {
    "id": "cp_JyBWvJHP2tfL",
    "kind": "property",
    "name": "Angama Mara",
    "handle": "angama_mara",
    "source": "own",
    "tags": ["luxury", "family"],
    "language": null,
    "active": true,
    "published": true,
    "last_published_at": "2026-11-20T09:14:03Z",
    "public_url": "https://pages.safariportal.app/pages/cp_8fK2mQ9xLr4T?shared=ac_xK3p9Qm2Tb4R",
    "location": { "latitude": -1.2763, "longitude": 34.9706, "address": "Oloololo Escarpment, Maasai Mara" },
    "area": { "id": "52", "name": "Masai Mara" },
    "country": { "id": "110", "code": "KE", "name": "Kenya" },
    "portfolios": ["Angama"],
    "created_at": "2025-03-02T11:40:00Z",
    "updated_at": "2026-11-20T09:13:58Z"
  }
}
```

### Content page fields

The list's four fields (`id`, `kind`, `name`, `handle`), and:

| Field               | Type             | Description |
| ------------------- | ---------------- | ----------- |
| `source`            | string           | `own`, `safari_portal` or `shared`: the values of the list's `source` filter |
| `tags`              | array of strings | The page's tags |
| `language`          | string \| null   | The language an AI translation wrote the page in; `null` for a page written directly |
| `active`            | boolean          | Whether the page is active |
| `published`         | boolean          | Whether the page has been published |
| `last_published_at` | string \| null   | When it was last published |
| `public_url`        | string \| null   | The public page, branded for your account: the link to hand a client. `null` until the page is published |
| `location`          | object \| null   | `latitude`, `longitude` and `address` of the page's map pin as published (as saved, for one of your own pages that was never published). `null` when it has none, and on another account's page that was never published |
| `area`              | object \| null   | `id` and `name` of the area a property or activity sits in. `null` for an area page and for kinds without one |
| `country`           | object \| null   | `id`, `code` and `name` of the page's country |
| `portfolios`        | array of strings | The portfolios a property belongs to; empty for every other kind |
| `created_at`        | string           | When the page was created |
| `updated_at`        | string           | When the page last changed, published or not |

| Status | Meaning                                         |
| ------ | ----------------------------------------------- |
| `200`  | Success                                         |
| `403`  | The token lacks the `contents:read` scope, or the account has no Content Library |
| `404`  | The account's Content Library does not list the page, the account does not exist, or you are not an agent member of it |
