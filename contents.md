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

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Type</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>id</code></td>
      <td>string</td>
      <td>The page's SQID (<code>cp_…</code>) — what an itinerary event takes as <code>content_id</code></td>
    </tr>
    <tr>
      <td><code>kind</code></td>
      <td>string</td>
      <td><code>property</code>, <code>area</code>, <code>activity</code>, <code>miscellaneous</code>, <code>about_us</code>, <code>about_safari</code> or <code>pre_travel_info</code></td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>string</td>
      <td>Page name as shown in the Content Library</td>
    </tr>
    <tr>
      <td><code>handle</code></td>
      <td>string</td>
      <td>The page's handle</td>
    </tr>
  </tbody>
</table>

## Scopes

<table>
  <thead>
    <tr>
      <th>Scope</th>
      <th width="100%">Endpoints</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>contents:read</code></td>
      <td>List, Retrieve</td>
    </tr>
  </tbody>
</table>

The Content Library is not part of a file, so `files:read` does not open it: an integration
that reads it asks for `contents:read` too. An app registered before this scope
shipped has to add it first — see [Scopes](authentication.md#scopes).

## Endpoints

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Path</th>
      <th>Scope</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>GET</code></td>
      <td><code>/acc/{account_id}/contents</code></td>
      <td><code>contents:read</code></td>
      <td>List content pages</td>
    </tr>
    <tr>
      <td><code>GET</code></td>
      <td><code>/acc/{account_id}/contents/{id}</code></td>
      <td><code>contents:read</code></td>
      <td>Retrieve a content page</td>
    </tr>
  </tbody>
</table>

## List content pages

```
GET /acc/{account_id}/contents
```

Requires `contents:read`. Paginated (see [Pagination](README.md#pagination)).

<table>
  <thead>
    <tr>
      <th>Query param</th>
      <th>Type</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>q</code></td>
      <td>string</td>
      <td>Optional. Every word must start a word of the page's name, handle, tags, area or country: <code>masai mar</code> finds &quot;Masai Mara&quot;, <code>asai</code> does not.</td>
    </tr>
    <tr>
      <td><code>kind</code></td>
      <td>string</td>
      <td>Optional. One page kind from the list above. Any other value returns <code>400</code>; an empty value is the same as leaving it out.</td>
    </tr>
    <tr>
      <td><code>source</code></td>
      <td>string</td>
      <td>Optional. <code>own</code>, <code>safari_portal</code> or <code>shared</code> — where the pages come from (the legacy <code>only_my</code> / <code>only_sp</code>). Any other value returns <code>400</code>; an empty value is the same as leaving it out.</td>
    </tr>
    <tr>
      <td><code>page</code></td>
      <td>integer</td>
      <td>Optional. 1-based page number.</td>
    </tr>
    <tr>
      <td><code>limit</code></td>
      <td>integer</td>
      <td>Optional. Page size, up to 100.</td>
    </tr>
  </tbody>
</table>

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

<table>
  <thead>
    <tr>
      <th>Status</th>
      <th width="100%">Meaning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>200</code></td>
      <td>Success</td>
    </tr>
    <tr>
      <td><code>400</code></td>
      <td><code>kind</code> or <code>source</code> is not one of its values</td>
    </tr>
    <tr>
      <td><code>403</code></td>
      <td>The token lacks the <code>contents:read</code> scope, or the account has no Content Library</td>
    </tr>
    <tr>
      <td><code>404</code></td>
      <td>The account does not exist or you are not an agent member of it</td>
    </tr>
  </tbody>
</table>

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

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Type</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>source</code></td>
      <td>string</td>
      <td><code>own</code>, <code>safari_portal</code> or <code>shared</code>: the values of the list's <code>source</code> filter</td>
    </tr>
    <tr>
      <td><code>tags</code></td>
      <td>array of strings</td>
      <td>The page's tags</td>
    </tr>
    <tr>
      <td><code>language</code></td>
      <td>string | null</td>
      <td>The language an AI translation wrote the page in; <code>null</code> for a page written directly</td>
    </tr>
    <tr>
      <td><code>active</code></td>
      <td>boolean</td>
      <td>Whether the page is active</td>
    </tr>
    <tr>
      <td><code>published</code></td>
      <td>boolean</td>
      <td>Whether the page has been published</td>
    </tr>
    <tr>
      <td><code>last_published_at</code></td>
      <td>string | null</td>
      <td>When it was last published</td>
    </tr>
    <tr>
      <td><code>public_url</code></td>
      <td>string | null</td>
      <td>The public page, branded for your account: the link to hand a client. <code>null</code> until the page is published</td>
    </tr>
    <tr>
      <td><code>location</code></td>
      <td>object | null</td>
      <td><code>latitude</code>, <code>longitude</code> and <code>address</code> of the page's map pin as published (as saved, for one of your own pages that was never published). <code>null</code> when it has none, and on another account's page that was never published</td>
    </tr>
    <tr>
      <td><code>area</code></td>
      <td>object | null</td>
      <td><code>id</code> and <code>name</code> of the area a property or activity sits in. <code>null</code> for an area page and for kinds without one</td>
    </tr>
    <tr>
      <td><code>country</code></td>
      <td>object | null</td>
      <td><code>id</code>, <code>code</code> and <code>name</code> of the page's country</td>
    </tr>
    <tr>
      <td><code>portfolios</code></td>
      <td>array of strings</td>
      <td>The portfolios a property belongs to; empty for every other kind</td>
    </tr>
    <tr>
      <td><code>created_at</code></td>
      <td>string</td>
      <td>When the page was created</td>
    </tr>
    <tr>
      <td><code>updated_at</code></td>
      <td>string</td>
      <td>When the page last changed, published or not</td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th>Status</th>
      <th width="100%">Meaning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>200</code></td>
      <td>Success</td>
    </tr>
    <tr>
      <td><code>403</code></td>
      <td>The token lacks the <code>contents:read</code> scope, or the account has no Content Library</td>
    </tr>
    <tr>
      <td><code>404</code></td>
      <td>The account's Content Library does not list the page, the account does not exist, or you are not an agent member of it</td>
    </tr>
  </tbody>
</table>
