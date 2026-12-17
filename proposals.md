# Proposals

A proposal is an **itinerary** or a **lookbook** on a file (trip / tour request); `kind` tells
them apart. Only the metadata is returned (title, who it was prepared for, trip dates on an
itinerary), not the page content. Proposals can be listed, retrieved, created, changed and
published; there is no delete yet. An itinerary's events have their own endpoints, see
[Proposal events](proposal_events.md).

You see a proposal when you can see its file (the same rules as [Files](files.md)). An
`{account_id}` you are not an agent member of returns `404`; a token bound to another account
returns `403`.

> **Replaces** the itineraries and lookbooks paths: `GET /itineraries`, `GET /lookbooks`, their
> file-nested paths and `POST /itineraries` are removed and answer `404`. See
> [Moving from the old paths](#moving-from-the-old-paths).

## The proposal object

```json
{
  "id": "727636",
  "kind": "itinerary",
  "file_id": "285865",
  "title": "Kenya Honeymoon",
  "prepared_for": "The Smith Family",
  "published": true,
  "last_published_at": "2026-11-11T03:59:11.903-05:00",
  "start_date": "2026-11-22",
  "end_date": "2026-12-05",
  "created_at": "2026-11-10T11:32:52.085-05:00",
  "updated_at": "2026-11-11T03:59:11.903-05:00"
}
```

### Proposal object fields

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
      <td>Unique identifier for the proposal</td>
    </tr>
    <tr>
      <td><code>kind</code></td>
      <td>string</td>
      <td><code>&quot;itinerary&quot;</code> or <code>&quot;lookbook&quot;</code></td>
    </tr>
    <tr>
      <td><code>file_id</code></td>
      <td>string</td>
      <td>ID of the file (trip / tour request) this proposal belongs to</td>
    </tr>
    <tr>
      <td><code>title</code></td>
      <td>string | null</td>
      <td>Internal title</td>
    </tr>
    <tr>
      <td><code>prepared_for</code></td>
      <td>string | null</td>
      <td>Who the proposal was prepared for</td>
    </tr>
    <tr>
      <td><code>published</code></td>
      <td>boolean</td>
      <td>Whether the proposal has a published version that travellers can see</td>
    </tr>
    <tr>
      <td><code>last_published_at</code></td>
      <td>string | null</td>
      <td>When it was last published (ISO 8601); <code>null</code> until it is first published</td>
    </tr>
    <tr>
      <td><code>start_date</code></td>
      <td>string | null</td>
      <td>Itinerary only. First trip day (<code>YYYY-MM-DD</code>), <code>null</code> without fixed dates</td>
    </tr>
    <tr>
      <td><code>end_date</code></td>
      <td>string | null</td>
      <td>Itinerary only. Last trip day (<code>YYYY-MM-DD</code>), <code>null</code> without fixed dates</td>
    </tr>
    <tr>
      <td><code>created_at</code></td>
      <td>string (ISO 8601)</td>
      <td>When the proposal was created</td>
    </tr>
    <tr>
      <td><code>updated_at</code></td>
      <td>string (ISO 8601)</td>
      <td>When the proposal was last updated</td>
    </tr>
    <tr>
      <td><code>countries</code></td>
      <td>array</td>
      <td>Retrieve only. Countries of the published version, <code>{ id, code, name }</code>; <code>[]</code> before publishing</td>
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
      <td><code>files:read</code></td>
      <td>List, Retrieve</td>
    </tr>
    <tr>
      <td><code>files:write</code></td>
      <td>Create, Update, Publish</td>
    </tr>
  </tbody>
</table>

Proposals reuse the [Files](files.md) scopes. A token holding `files:write` but not
`files:read` may create, change and publish a proposal; the response then carries only its `id`.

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
      <td><code>/acc/{account_id}/proposals</code></td>
      <td><code>files:read</code></td>
      <td>List proposals</td>
    </tr>
    <tr>
      <td><code>GET</code></td>
      <td><code>/acc/{account_id}/proposals/{id}</code></td>
      <td><code>files:read</code></td>
      <td>Retrieve a single proposal</td>
    </tr>
    <tr>
      <td><code>POST</code></td>
      <td><code>/acc/{account_id}/proposals</code></td>
      <td><code>files:write</code></td>
      <td>Create a proposal</td>
    </tr>
    <tr>
      <td><code>PATCH</code></td>
      <td><code>/acc/{account_id}/proposals/{id}</code></td>
      <td><code>files:write</code></td>
      <td>Change a proposal's details</td>
    </tr>
    <tr>
      <td><code>POST</code></td>
      <td><code>/acc/{account_id}/proposals/{id}/publication</code></td>
      <td><code>files:write</code></td>
      <td>Publish a proposal</td>
    </tr>
  </tbody>
</table>

## List proposals

```
GET /acc/{account_id}/proposals
```

Requires `files:read`. Lists itineraries and lookbooks on the files you can see, drafts
included, newest first. The list is paged: [pagination](README.md#pagination).

<table>
  <thead>
    <tr>
      <th>Query param</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>file_id</code></td>
      <td>Only this file. A file you cannot see returns <code>404</code></td>
    </tr>
    <tr>
      <td><code>kind</code></td>
      <td><code>itinerary</code> or <code>lookbook</code>. Any other value returns <code>400</code></td>
    </tr>
    <tr>
      <td><code>published</code></td>
      <td><code>true</code> — only published proposals</td>
    </tr>
    <tr>
      <td><code>country_codes</code></td>
      <td>Country codes, comma-separated (e.g. <code>KE,TZ</code>). Only published proposals with one of these countries</td>
    </tr>
    <tr>
      <td><code>page</code></td>
      <td>Page number (default <code>1</code>)</td>
    </tr>
    <tr>
      <td><code>limit</code></td>
      <td>Items per page (default <code>25</code>, maximum <code>100</code>)</td>
    </tr>
  </tbody>
</table>

```bash
curl "https://connect.safariportal.dev/acc/{account_id}/proposals?file_id=285880" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": [
    {
      "id": "727667",
      "kind": "itinerary",
      "file_id": "285880",
      "title": "Okavango Honeymoon",
      "prepared_for": null,
      "published": true,
      "last_published_at": "2026-11-26T07:50:12.114-05:00",
      "start_date": null,
      "end_date": null,
      "created_at": "2026-11-26T07:43:09.563-05:00",
      "updated_at": "2026-11-26T07:43:09.799-05:00"
    },
    {
      "id": "727666",
      "kind": "lookbook",
      "file_id": "285880",
      "title": "Okavango Honeymoon Ideas",
      "prepared_for": "The Smith Family",
      "published": false,
      "last_published_at": null,
      "created_at": "2026-11-26T07:43:08.899-05:00",
      "updated_at": "2026-11-26T07:43:09.459-05:00"
    }
  ],
  "meta": {
    "total_count": 2,
    "total_pages": 1,
    "current_page": 1,
    "current_count": 2,
    "next_page": null,
    "prev_page": null,
    "first_page": true,
    "last_page": true,
    "out_of_range": false
  }
}
```

### Moving from the old paths

<table>
  <thead>
    <tr>
      <th>Instead of</th>
      <th width="100%">Send</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>GET /itineraries</code></td>
      <td><code>GET /proposals?kind=itinerary</code></td>
    </tr>
    <tr>
      <td><code>GET /files/{file_id}/itineraries</code></td>
      <td><code>GET /proposals?file_id=…&amp;kind=itinerary</code></td>
    </tr>
    <tr>
      <td><code>GET /files/{file_id}/lookbooks</code></td>
      <td><code>GET /proposals?file_id=…&amp;kind=lookbook</code></td>
    </tr>
    <tr>
      <td><code>GET /lookbooks</code></td>
      <td><code>GET /proposals?kind=lookbook&amp;published=true</code> (only on the files you can see)</td>
    </tr>
    <tr>
      <td><code>GET /itineraries/{id}</code></td>
      <td><code>GET /proposals/{id}</code></td>
    </tr>
    <tr>
      <td><code>GET /files/{file_id}/itineraries/{id}</code></td>
      <td><code>GET /proposals/{id}</code></td>
    </tr>
    <tr>
      <td><code>GET /files/{file_id}/lookbooks/{id}</code></td>
      <td><code>GET /proposals/{id}</code></td>
    </tr>
    <tr>
      <td><code>POST /itineraries</code></td>
      <td><a href="#create-a-proposal"><code>POST /proposals</code></a> with <code>kind: itinerary</code>, without <code>events</code></td>
    </tr>
  </tbody>
</table>

A proposal row has `kind` instead of `version`, and no `confirmed`.

## Retrieve a single proposal

```
GET /acc/{account_id}/proposals/{id}
```

Requires `files:read`. Returns one itinerary or lookbook, with its `countries`. An unknown or
deleted proposal, or one on a file you cannot see, returns `404`.

```bash
curl "https://connect.safariportal.dev/acc/{account_id}/proposals/{id}" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": {
    "id": "727636",
    "kind": "itinerary",
    "file_id": "285865",
    "title": "Kenya Honeymoon",
    "prepared_for": "",
    "published": true,
    "last_published_at": "2026-11-11T03:59:11.903-05:00",
    "start_date": "2026-11-22",
    "end_date": "2026-12-05",
    "created_at": "2026-11-10T11:32:52.085-05:00",
    "updated_at": "2026-11-11T03:59:11.903-05:00",
    "countries": [
      { "id": "115", "code": "KE", "name": "Kenya" }
    ]
  }
}
```

A lookbook has the same shape without `start_date` and `end_date`.

## Create a proposal

```
POST /acc/{account_id}/proposals
```

Send an `Idempotency-Key` header to make a retry safe — see [Idempotent requests](README.md#idempotent-requests).

Requires `files:write`; a lookbook also needs v3 lookbooks enabled on the account.
Either kind is created unpublished and with no mobile app chosen: an itinerary on the Calendar
Builder with its default pages, a lookbook with no library pages picked. The body is wrapped in
a `proposal` envelope; `file_id` is read only from it. A body sent without the envelope
answers 400 when it has none of `kind`, `title`, `prepared_for` or `subheadline` at the top
level; otherwise its `file_id` is lost, so with a known `kind` it answers 422
`file_id is required`.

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
      <td><code>kind</code></td>
      <td>string</td>
      <td><strong>Required.</strong> <code>itinerary</code> or <code>lookbook</code></td>
    </tr>
    <tr>
      <td><code>file_id</code></td>
      <td>string</td>
      <td><strong>Required.</strong> The file the proposal belongs to; it must be a file you can see</td>
    </tr>
    <tr>
      <td><code>title</code></td>
      <td>string</td>
      <td><strong>Required.</strong> Internal title</td>
    </tr>
    <tr>
      <td><code>prepared_for</code></td>
      <td>string | null</td>
      <td>Who the proposal is for</td>
    </tr>
    <tr>
      <td><code>subheadline</code></td>
      <td>string | null</td>
      <td>Subheadline shown under the title</td>
    </tr>
  </tbody>
</table>

Only the proposal's own fields are written. `events` is not part of this request and is
dropped like any other field the endpoint does not know: an itinerary is created with no
events and no dates. Add events afterwards, one per request, with
[Add an event](proposal_events.md#add-an-event).

```bash
curl -X POST "https://connect.safariportal.dev/acc/{account_id}/proposals" \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: 6f1c2b8e-3f4a-4c55-9a1e-2d7b0c9e8f10" \
  -d '{ "proposal": { "kind": "lookbook", "file_id": "285880", "title": "Okavango Honeymoon Ideas", "prepared_for": "The Smith Family" } }'
```

**Response `201`** — the proposal, as [Retrieve](#retrieve-a-single-proposal) returns it.

<table>
  <thead>
    <tr>
      <th>Status</th>
      <th width="100%">When</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>400</code></td>
      <td>No <code>proposal</code> object and none of <code>kind</code>, <code>title</code>, <code>prepared_for</code>, <code>subheadline</code> at the top level; the body is not valid JSON</td>
    </tr>
    <tr>
      <td><code>403</code></td>
      <td>The token lacks <code>files:write</code>, is bound to another account, or the account cannot create this kind: its plan has no Itineraries, or a lookbook on an account without v3 lookbooks yet</td>
    </tr>
    <tr>
      <td><code>404</code></td>
      <td>You are not an agent member of <code>{account_id}</code></td>
    </tr>
    <tr>
      <td><code>409</code></td>
      <td>A request with the same <code>Idempotency-Key</code> is still running</td>
    </tr>
    <tr>
      <td><code>422</code></td>
      <td>Missing <code>kind</code> or a kind other than <code>itinerary</code> / <code>lookbook</code>; missing <code>file_id</code> or a file that does not exist, belongs to another account or you may not see; missing <code>title</code></td>
    </tr>
    <tr>
      <td><code>429</code></td>
      <td>More than ten create requests in a minute on one token, refused ones included, except a <code>404</code> or a <code>403</code> for the token's scope or account, or the token's shared budget in <a href="README.md#rate-limits">Rate limits</a> is spent; wait the seconds <code>Retry-After</code> gives and resend</td>
    </tr>
  </tbody>
</table>

## Update a proposal

```
PATCH /acc/{account_id}/proposals/{id}
```

Requires `files:write`. Changes the proposal's details as the builder's details form does, so
the Cover Page shows the new text. Send only the fields to change, in a `proposal` envelope;
the rest keep their values. A body sent without the envelope is read as one when its fields are
at the top level. The change is made to the draft: travellers see it once you
[publish](#publish-a-proposal).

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
      <td><code>title</code></td>
      <td>string</td>
      <td>Internal title; cannot be blank</td>
    </tr>
    <tr>
      <td><code>prepared_for</code></td>
      <td>string | null</td>
      <td>Who the proposal is for</td>
    </tr>
    <tr>
      <td><code>subheadline</code></td>
      <td>string | null</td>
      <td>Subheadline shown under the title</td>
    </tr>
  </tbody>
</table>

`kind` and `file_id` cannot be changed.

```bash
curl -X PATCH "https://connect.safariportal.dev/acc/{account_id}/proposals/{id}" \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{ "proposal": { "title": "Kenya Honeymoon" } }'
```

**Response `200`**: the proposal, as [Retrieve](#retrieve-a-single-proposal) returns it.

<table>
  <thead>
    <tr>
      <th>Status</th>
      <th width="100%">When</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>400</code></td>
      <td>No <code>proposal</code> object and none of <code>title</code>, <code>prepared_for</code>, <code>subheadline</code> at the top level; a <code>proposal</code> with none of them; the body is not valid JSON</td>
    </tr>
    <tr>
      <td><code>403</code></td>
      <td>The token lacks <code>files:write</code> or is bound to another account, or the account may not edit this proposal: its plan has no Itineraries, or its kind is not on v3 yet</td>
    </tr>
    <tr>
      <td><code>404</code></td>
      <td>An unknown or deleted proposal, one on a file you cannot see, or you are not an agent member of <code>{account_id}</code></td>
    </tr>
    <tr>
      <td><code>422</code></td>
      <td><code>kind</code> or <code>file_id</code> sent (<code>source</code> names it); a blank <code>title</code></td>
    </tr>
  </tbody>
</table>

## Publish a proposal

```
POST /acc/{account_id}/proposals/{id}/publication
```

Requires `files:write`. Publishes the proposal's draft, as the builder's Publish button does:
anyone holding the proposal's link sees this version from now on, and the companies it is
shared with are told it was published. No request body. Make your changes first, then publish
once. Publishing again with nothing changed makes another published version with the same
content.

```bash
curl -X POST "https://connect.safariportal.dev/acc/{account_id}/proposals/{id}/publication" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**: the proposal, as [Retrieve](#retrieve-a-single-proposal) returns it, with
`published: true` and the new `last_published_at`.

<table>
  <thead>
    <tr>
      <th>Status</th>
      <th width="100%">When</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>403</code></td>
      <td>As for <a href="#update-a-proposal">Update</a></td>
    </tr>
    <tr>
      <td><code>404</code></td>
      <td>As for <a href="#update-a-proposal">Update</a></td>
    </tr>
    <tr>
      <td><code>429</code></td>
      <td>More than ten publish requests in a minute on one token; wait the seconds <code>Retry-After</code> gives</td>
    </tr>
  </tbody>
</table>

See [Errors](README.md#errors) and [Pagination](README.md#pagination) in the README for
shared conventions.
