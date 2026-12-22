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

| Field               | Type              | Description                                                                                     |
| ------------------- | ----------------- | ----------------------------------------------------------------------------------------------- |
| `id`                | string            | Unique identifier for the proposal                                                              |
| `kind`              | string            | `"itinerary"` or `"lookbook"`                                                                   |
| `file_id`           | string            | ID of the file (trip / tour request) this proposal belongs to                                   |
| `title`             | string \| null    | Internal title                                                                                  |
| `prepared_for`      | string \| null    | Who the proposal was prepared for                                                               |
| `published`         | boolean           | Whether the proposal has a published version that travellers can see                            |
| `last_published_at` | string \| null    | When it was last published (ISO 8601); `null` until it is first published                       |
| `start_date`        | string \| null    | Itinerary only. First trip day (`YYYY-MM-DD`), `null` without fixed dates                       |
| `end_date`          | string \| null    | Itinerary only. Last trip day (`YYYY-MM-DD`), `null` without fixed dates                        |
| `created_at`        | string (ISO 8601) | When the proposal was created                                                                   |
| `updated_at`        | string (ISO 8601) | When the proposal was last updated                                                              |
| `countries`         | array             | Retrieve only. Countries of the published version, `{ id, code, name }`; `[]` before publishing |

## Scopes

| Scope         | Endpoints               |
| ------------- | ----------------------- |
| `files:read`  | List, Retrieve          |
| `files:write` | Create, Update, Publish |

Proposals reuse the [Files](files.md) scopes. A token holding `files:write` but not
`files:read` may create, change and publish a proposal; the response then carries only its `id`.

Creating, changing and publishing proposals is enabled per account. On an account without it,
these requests answer `403`; ask Safari Portal support to enable it.

## Endpoints

| Method  | Path                                           | Scope         | Description                 |
| ------- | ---------------------------------------------- | ------------- | --------------------------- |
| `GET`   | `/acc/{account_id}/proposals`                  | `files:read`  | List proposals              |
| `GET`   | `/acc/{account_id}/proposals/{id}`             | `files:read`  | Retrieve a single proposal  |
| `POST`  | `/acc/{account_id}/proposals`                  | `files:write` | Create a proposal           |
| `PATCH` | `/acc/{account_id}/proposals/{id}`             | `files:write` | Change a proposal's details |
| `POST`  | `/acc/{account_id}/proposals/{id}/publication` | `files:write` | Publish a proposal          |

## List proposals

```
GET /acc/{account_id}/proposals
```

Requires `files:read`. Lists itineraries and lookbooks on the files you can see, drafts
included, newest first. The list is paged: [pagination](README.md#pagination).

| Query param     | Description                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------------- |
| `file_id`       | Only this file. A file you cannot see returns `404`                                               |
| `kind`          | `itinerary` or `lookbook`. Any other value returns `400`                                          |
| `published`     | `true` — only published proposals                                                                 |
| `country_codes` | Country codes, comma-separated (e.g. `KE,TZ`). Only published proposals with one of these countries |
| `page`          | Page number (default `1`)                                                                         |
| `limit`         | Items per page (default `25`, maximum `100`)                                                      |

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

| Instead of                         | Send                                       |
| ---------------------------------- | ------------------------------------------ |
| `GET /itineraries`                 | `GET /proposals?kind=itinerary`            |
| `GET /files/{file_id}/itineraries` | `GET /proposals?file_id=…&kind=itinerary`  |
| `GET /files/{file_id}/lookbooks`   | `GET /proposals?file_id=…&kind=lookbook`   |
| `GET /lookbooks`                   | `GET /proposals?kind=lookbook&published=true` (only on the files you can see) |
| `GET /itineraries/{id}`            | `GET /proposals/{id}`                      |
| `GET /files/{file_id}/itineraries/{id}` | `GET /proposals/{id}`                 |
| `GET /files/{file_id}/lookbooks/{id}`   | `GET /proposals/{id}`                 |
| `POST /itineraries`                | [`POST /proposals`](#create-a-proposal) with `kind: itinerary`, without `events` |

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

| Field          | Type           | Description                                                          |
| -------------- | -------------- | -------------------------------------------------------------------- |
| `kind`         | string         | **Required.** `itinerary` or `lookbook`                              |
| `file_id`      | string         | **Required.** The file the proposal belongs to; it must be a file you can see |
| `title`        | string         | **Required.** Internal title                                         |
| `prepared_for` | string \| null | Who the proposal is for                                              |
| `subheadline`  | string \| null | Subheadline shown under the title                                    |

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

| Status | When                                                                                          |
| ------ | --------------------------------------------------------------------------------------------- |
| `400`  | No `proposal` object and none of `kind`, `title`, `prepared_for`, `subheadline` at the top level; the body is not valid JSON |
| `403`  | The token lacks `files:write`, is bound to another account, the account has no proposal writes through the API, or it cannot create this kind: its plan has no Itineraries, or a lookbook on an account without v3 lookbooks yet |
| `404`  | You are not an agent member of `{account_id}`                                                 |
| `409`  | A request with the same `Idempotency-Key` is still running                                    |
| `422`  | Missing `kind` or a kind other than `itinerary` / `lookbook`; missing `file_id` or a file that does not exist, belongs to another account or you may not see; missing `title` |
| `429`  | More than ten create requests in a minute on one token, refused ones included, except a `404` or a `403` for the token's scope or account, or the token's shared budget in [Rate limits](README.md#rate-limits) is spent; wait the seconds `Retry-After` gives and resend |

## Update a proposal

```
PATCH /acc/{account_id}/proposals/{id}
```

Requires `files:write`. Changes the proposal's details as the builder's details form does, so
the Cover Page shows the new text. Send only the fields to change, in a `proposal` envelope;
the rest keep their values. A body sent without the envelope is read as one when its fields are
at the top level. The change is made to the draft: travellers see it once you
[publish](#publish-a-proposal).

| Field          | Type           | Description                       |
| -------------- | -------------- | --------------------------------- |
| `title`        | string         | Internal title; cannot be blank   |
| `prepared_for` | string \| null | Who the proposal is for           |
| `subheadline`  | string \| null | Subheadline shown under the title |

`kind` and `file_id` cannot be changed.

```bash
curl -X PATCH "https://connect.safariportal.dev/acc/{account_id}/proposals/{id}" \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{ "proposal": { "title": "Kenya Honeymoon" } }'
```

**Response `200`**: the proposal, as [Retrieve](#retrieve-a-single-proposal) returns it.

| Status | When                                                                                     |
| ------ | ---------------------------------------------------------------------------------------- |
| `400`  | No `proposal` object and none of `title`, `prepared_for`, `subheadline` at the top level; a `proposal` with none of them; the body is not valid JSON |
| `403`  | The token lacks `files:write`, is bound to another account, the account has no proposal writes through the API, or it may not edit this proposal: its plan has no Itineraries, or its kind is not on v3 yet |
| `404`  | An unknown or deleted proposal, one on a file you cannot see, or you are not an agent member of `{account_id}` |
| `422`  | `kind` or `file_id` sent (`source` names it); a blank `title`                            |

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

| Status | When                                                                                     |
| ------ | ---------------------------------------------------------------------------------------- |
| `403`  | As for [Update](#update-a-proposal)                                                      |
| `404`  | As for [Update](#update-a-proposal)                                                      |
| `429`  | More than ten publish requests in a minute on one token; wait the seconds `Retry-After` gives |

See [Errors](README.md#errors) and [Pagination](README.md#pagination) in the README for
shared conventions.
