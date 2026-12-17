# Safari Portal Connect API

> ℹ️ This documentation is published automatically from Safari Portal's source.
> Don't edit it here — changes are overwritten on the next sync.

The Connect API is a JSON HTTP API for building integrations on top of Safari Portal.
Access is authorized per user and per account using OAuth 2.1, so an integration acts
on behalf of a specific member within a specific account, limited to the scopes the
user granted.

> [!WARNING]
> **The Connect API is still in active development.** Endpoints, fields and ids can
> change, and a breaking change can ship without a deprecation period. The
> [changelog](CHANGELOG.md) lists the changes from 2 December 2026 on, with breaking changes marked.

- **Base URL:** `https://connect.safariportal.dev`
- **Format:** JSON only (`Content-Type: application/json` for request bodies)
- **Auth:** OAuth 2.1 bearer tokens — see [Authentication](authentication.md)

> **OpenAPI 3.0 spec:** the full API is described in [`openapi.yaml`](openapi.yaml) — use it
> for code generation, client SDKs, and tooling.

> **Bruno collection:** a ready-to-run [Bruno](https://usebruno.com) collection lives in
> [`bruno/`](bruno/README.md), generated from `openapi.yaml`, for exercising every endpoint.

> The Connect API is hosted on a dedicated, cookie-free domain. It never relies on
> browser session cookies; every request authenticates with a bearer token.

## Quickstart

1. Register an app under **Settings → Integrations → OAuth Applications** to get a
   `client_id` / `client_secret` — see [Authentication](authentication.md#registering-a-client).
2. Send the user through the authorization flow to obtain an access token.
3. Call the API with `Authorization: Bearer <access_token>`:

```bash
curl https://connect.safariportal.dev/accounts \
  -H "Authorization: Bearer <access_token>"
```

   The response lists the accounts your token may act on. Use the `id` from that
   response as `{account_id}` in all resource paths:

```bash
curl https://connect.safariportal.dev/acc/{account_id}/contacts \
  -H "Authorization: Bearer <access_token>"
```

## Endpoints

Every path below is relative to `https://connect.safariportal.dev/acc/{account_id}`. Each
description links to the full reference for that endpoint.

> **Start here:** ![GET](https://img.shields.io/badge/GET-0969da) `/accounts` lists the
> accounts your token can act on (no scope needed). Use the returned `id` as `{account_id}` —
> see [Accounts](accounts.md#list-accounts).

### Contacts

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Endpoint</th>
      <th>Scope</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/contacts</code></td>
      <td><code>contacts:read</code></td>
      <td><a href="contacts.md#list-contacts">List / filter contacts</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/contacts/{id}</code></td>
      <td><code>contacts:read</code></td>
      <td><a href="contacts.md#retrieve-a-contact">Retrieve a contact</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/POST-1a7f37" alt="POST" /></td>
      <td><code>/contacts</code></td>
      <td><code>contacts:write</code></td>
      <td><a href="contacts.md#create-a-contact-traveler">Create a traveler</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/PATCH-9a6700" alt="PATCH" /></td>
      <td><code>/contacts/{id}</code></td>
      <td><code>contacts:write</code></td>
      <td><a href="contacts.md#update-a-contact-traveler">Update a traveler</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/DELETE-cf222e" alt="DELETE" /></td>
      <td><code>/contacts/{id}</code></td>
      <td><code>contacts:delete</code></td>
      <td><a href="contacts.md#delete-a-contact">Delete a contact</a></td>
    </tr>
  </tbody>
</table>

### Files

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Endpoint</th>
      <th>Scope</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/files</code></td>
      <td><code>files:read</code></td>
      <td><a href="files.md#list-files">List / filter files</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/files/{id}</code></td>
      <td><code>files:read</code></td>
      <td><a href="files.md#retrieve-a-file">Retrieve a file</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/POST-1a7f37" alt="POST" /></td>
      <td><code>/files</code></td>
      <td><code>files:write</code></td>
      <td><a href="files.md#create-a-file">Create a file (as a lead)</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/PATCH-9a6700" alt="PATCH" /></td>
      <td><code>/files/{id}</code></td>
      <td><code>files:write</code></td>
      <td><a href="files.md#update-a-file">Update a file</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/DELETE-cf222e" alt="DELETE" /></td>
      <td><code>/files/{id}</code></td>
      <td><code>files:delete</code></td>
      <td><a href="files.md#delete-a-file">Delete a file</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/files/{file_id}/events</code></td>
      <td><code>files:read</code></td>
      <td><a href="file_events.md#list-a-files-events">List a file's events</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/files/{file_id}/notes</code></td>
      <td><code>files:read</code></td>
      <td><a href="file_notes.md#list-a-files-notes">List a file's notes</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/files/{file_id}/notes/{id}</code></td>
      <td><code>files:read</code></td>
      <td><a href="file_notes.md#retrieve-a-note">Retrieve a file note</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/POST-1a7f37" alt="POST" /></td>
      <td><code>/files/{file_id}/notes</code></td>
      <td><code>files:write</code></td>
      <td><a href="file_notes.md#add-a-note-to-a-file">Add a note to a file</a></td>
    </tr>
  </tbody>
</table>

### Proposals

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Endpoint</th>
      <th>Scope</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/proposals</code></td>
      <td><code>files:read</code></td>
      <td><a href="proposals.md#list-proposals">List itineraries and lookbooks, by file, kind, published state or country</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/proposals/{id}</code></td>
      <td><code>files:read</code></td>
      <td><a href="proposals.md#retrieve-a-single-proposal">Retrieve an itinerary or a lookbook</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/POST-1a7f37" alt="POST" /></td>
      <td><code>/proposals</code></td>
      <td><code>files:write</code></td>
      <td><a href="proposals.md#create-a-proposal">Create a v3 itinerary or lookbook</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/PATCH-9a6700" alt="PATCH" /></td>
      <td><code>/proposals/{id}</code></td>
      <td><code>files:write</code></td>
      <td><a href="proposals.md#update-a-proposal">Change an itinerary's or lookbook's details</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/POST-1a7f37" alt="POST" /></td>
      <td><code>/proposals/{id}/publication</code></td>
      <td><code>files:write</code></td>
      <td><a href="proposals.md#publish-a-proposal">Publish an itinerary or lookbook</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/proposals/{proposal_id}/events</code></td>
      <td><code>files:read</code></td>
      <td><a href="proposal_events.md#list-an-itinerarys-events">List an itinerary's events</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/proposals/{proposal_id}/events/{id}</code></td>
      <td><code>files:read</code></td>
      <td><a href="proposal_events.md#retrieve-a-single-event">Retrieve an event</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/POST-1a7f37" alt="POST" /></td>
      <td><code>/proposals/{proposal_id}/events</code></td>
      <td><code>files:write</code></td>
      <td><a href="proposal_events.md#add-an-event">Add an event to an itinerary</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/PATCH-9a6700" alt="PATCH" /></td>
      <td><code>/proposals/{proposal_id}/events/{id}</code></td>
      <td><code>files:write</code></td>
      <td><a href="proposal_events.md#change-an-event">Change an event</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/DELETE-cf222e" alt="DELETE" /></td>
      <td><code>/proposals/{proposal_id}/events/{id}</code></td>
      <td><code>files:write</code></td>
      <td><a href="proposal_events.md#delete-an-event">Delete an event</a></td>
    </tr>
  </tbody>
</table>

### Contents

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Endpoint</th>
      <th>Scope</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/contents</code></td>
      <td><code>contents:read</code></td>
      <td><a href="contents.md#list-content-pages">Search Content Library pages for a <code>content_id</code></a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/contents/{id}</code></td>
      <td><code>contents:read</code></td>
      <td><a href="contents.md#retrieve-a-content-page">Retrieve a content page</a></td>
    </tr>
  </tbody>
</table>

### Forms

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Endpoint</th>
      <th>Scope</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/forms</code></td>
      <td><code>forms:read</code></td>
      <td><a href="forms.md#list-forms">List forms</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/forms/{id}</code></td>
      <td><code>forms:read</code></td>
      <td><a href="forms.md#retrieve-a-form">Retrieve a form</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/forms/{form_id}/submissions</code></td>
      <td><code>forms:read</code></td>
      <td><a href="form_submissions.md#list-a-forms-submissions">List a form's submissions</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/form_submissions/{id}</code></td>
      <td><code>forms:read</code></td>
      <td><a href="form_submissions.md#retrieve-a-submission">Retrieve a submission</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/contacts/{contact_id}/form_submissions</code></td>
      <td><code>forms:read</code></td>
      <td><a href="form_submissions.md#list-a-contacts-submissions">List a contact's submissions</a></td>
    </tr>
  </tbody>
</table>

### Financials

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Endpoint</th>
      <th>Scope</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/invoices</code></td>
      <td><code>financials:read</code></td>
      <td><a href="invoices.md#list-invoices">List invoices</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/invoices/{id}</code></td>
      <td><code>financials:read</code></td>
      <td><a href="invoices.md#retrieve-an-invoice">Retrieve an invoice with payments</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/expenses</code></td>
      <td><code>financials:read</code></td>
      <td><a href="expenses.md#list-expenses">List expenses</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/expenses/{id}</code></td>
      <td><code>financials:read</code></td>
      <td><a href="expenses.md#retrieve-an-expense">Retrieve an expense with payments</a></td>
    </tr>
  </tbody>
</table>

### Tasks

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Endpoint</th>
      <th>Scope</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/tasks</code></td>
      <td><code>tasks:read</code></td>
      <td><a href="tasks.md#list-tasks">List / filter tasks</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/tasks/{id}</code></td>
      <td><code>tasks:read</code></td>
      <td><a href="tasks.md#retrieve-a-task">Retrieve a task</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/POST-1a7f37" alt="POST" /></td>
      <td><code>/tasks</code></td>
      <td><code>tasks:write</code></td>
      <td><a href="tasks.md#create-a-task">Create a task on a file</a></td>
    </tr>
  </tbody>
</table>

### Webhook Events

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Endpoint</th>
      <th>Scope</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/webhook_events</code></td>
      <td>any read scope</td>
      <td><a href="webhook_events.md#list-events">List events, for catching up after downtime</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/webhook_events/{id}</code></td>
      <td>any read scope</td>
      <td><a href="webhook_events.md#retrieve-an-event">Retrieve an event</a></td>
    </tr>
  </tbody>
</table>

### Users

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Endpoint</th>
      <th>Scope</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/users</code></td>
      <td><code>users:read</code></td>
      <td><a href="users.md#list-users">List team members</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/users/{id}</code></td>
      <td><code>users:read</code></td>
      <td><a href="users.md#retrieve-a-user">Retrieve a team member</a></td>
    </tr>
  </tbody>
</table>

### Lookups

<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>Endpoint</th>
      <th>Scope</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/contact_custom_fields</code></td>
      <td><code>contacts:read</code></td>
      <td><a href="contact_custom_fields.md#list-custom-fields">Traveler custom fields</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/file_sources</code></td>
      <td><code>files:read</code></td>
      <td><a href="file_sources.md#list-sources">Lead sources</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/file_trip_types</code></td>
      <td><code>files:read</code></td>
      <td><a href="file_trip_types.md#list-trip-types">Trip types</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/file_travel_regions</code></td>
      <td><code>files:read</code></td>
      <td><a href="file_travel_regions.md#list-travel-regions">Travel regions</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/file_channels</code></td>
      <td><code>files:read</code></td>
      <td><a href="file_channels.md#list-channels">Built-in channels</a></td>
    </tr>
    <tr>
      <td><img src="https://img.shields.io/badge/GET-0969da" alt="GET" /></td>
      <td><code>/file_stages</code></td>
      <td><code>files:read</code></td>
      <td><a href="file_stages.md#list-stages">Pipeline stages</a></td>
    </tr>
  </tbody>
</table>

A token must carry the scope an endpoint requires, and the authorizing member must hold the
matching permission in the account — see [Authentication](authentication.md#scopes). Write
scopes are declinable at consent, so a grant may come back read-only.

## Webhooks

Get notified when records are created, or files change, instead of polling — see [Webhooks](webhooks.md). To
catch up after downtime, see [Webhook Events](webhook_events.md).

## Conventions

### Account in the URL

All resource paths are nested under `/acc/{account_id}/…`. The `{account_id}` must be
an account you are an agent member of. Requesting an account you are not a member of
returns `404`. A token bound to a single account may only address that account;
addressing any other account returns `403`.

Call `GET /accounts` first to discover the account ids available to your token. Tokens
bound to a single account list only that account.

### Identifiers

All resource identifiers — `id` and every `*_id` / `*_ids` field — are returned as
**strings**, not numbers. Safari Portal IDs are larger than the 2⁵³ range a JavaScript
`number` can hold exactly, so parsing them as numbers silently corrupts them (a later
request built from a corrupted id then fails as a `404`). Treat IDs as opaque strings:
store them as strings and pass them back verbatim.

### Response envelope

Successful responses wrap the payload in a `data` key. List endpoints also include a
`meta` object with pagination details.

```json
{
  "data": { "id": "123", "first_name": "Jane" }
}
```

```json
{
  "data": [ { "id": "123" }, { "id": "124" } ],
  "meta": {
    "total_count": 240,
    "total_pages": 10,
    "current_page": 1,
    "current_count": 25,
    "next_page": 2,
    "prev_page": null,
    "first_page": true,
    "last_page": false,
    "out_of_range": false
  }
}
```

### Pagination

List endpoints accept:

<table>
  <thead>
    <tr>
      <th>Param</th>
      <th>Default</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>page</code></td>
      <td><code>1</code></td>
      <td>Page number (1-based)</td>
    </tr>
    <tr>
      <td><code>limit</code></td>
      <td><code>25</code></td>
      <td>Items per page — clamped to a maximum of <code>100</code></td>
    </tr>
  </tbody>
</table>

### Rate limits

Each access token gets its own budget for each resource (contacts, files, tasks and so on):

<table>
  <thead>
    <tr>
      <th>Requests</th>
      <th width="100%">Budget</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Any request</td>
      <td><code>20</code> per 10 seconds</td>
    </tr>
    <tr>
      <td>List requests (<code>GET</code> on a collection)</td>
      <td><code>10</code> per 10 seconds</td>
    </tr>
    <tr>
      <td><a href="proposals.md#create-a-proposal">Proposal create</a></td>
      <td><code>10</code> per minute</td>
    </tr>
    <tr>
      <td><a href="proposals.md#publish-a-proposal">Proposal publish</a></td>
      <td><code>10</code> per minute</td>
    </tr>
  </tbody>
</table>

A request that goes over a budget gets `429` with the error envelope and a `Retry-After`
header giving the seconds to wait: the length of that budget's window (`10`, or `60` for
proposal create and publish). Refused requests count toward the budget, so back off rather
than retrying at once.

The OAuth endpoints are limited per IP address instead, since they run before a token
exists: `/oauth/token` takes `120` requests a minute and `/oauth/register` (dynamic client
registration) `30` a minute. Over the limit they answer `429` with an OAuth error body
(`{"error": "too_many_requests"}`) and `Retry-After`.

### Idempotent requests

A create (`POST`) that times out or drops its connection may still have succeeded. To retry
it safely, send a unique `Idempotency-Key` header (a UUID, say, up to 255 characters) and
resend the same request with the same key:

```bash
curl -X POST https://connect.safariportal.dev/acc/{account_id}/tasks \
  -H "Authorization: Bearer <access_token>" \
  -H "Idempotency-Key: 5f0c7a52-8e1b-4d8e-9a57-3b1f6f0d2c11" \
  -H "Content-Type: application/json" \
  -d '{ "task": { "file_id": "42", "name": "Chase the deposit", "due_date": "2026-08-14" } }'
```

- A repeat with the same key and the same request (method, path and body) creates nothing.
  It gets the first response back, with an `Idempotent-Replayed: true` header, and no second
  webhook event is sent.
- The same key with a different request is a `422`. A repeat while the first request is
  still running is a `409`; retry it once that request has finished.
- A server error (`500`) is kept too, because the record may have been saved before it: a
  retry with the same key gets the `500` back and creates nothing. Check whether the record
  exists, and send any new attempt with a new key.
- Any other failed create (a `4xx`) releases its key, so a retry with the same key runs again.
  The `409` and `422` above come from the key check, not the create, and leave the first
  request's key as it was.
- A request still unanswered after 5 minutes is treated as dead: a retry then runs again
  instead of getting `409`.
- Keys belong to the authorization: they survive refreshing the access token, and two apps
  (or two accounts) never share one. A key expires 24 hours after its first use.
- Without the header nothing changes: every request runs.

### Errors

Errors use a consistent envelope and the matching HTTP status code:

```json
{
  "errors": {
    "status": 422,
    "title": "Validation failed",
    "description": "First name can't be blank, Last name can't be blank"
  }
}
```

<table>
  <thead>
    <tr>
      <th>Status</th>
      <th width="100%">Meaning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>400</code></td>
      <td>The request body is not valid JSON, or not the shape the endpoint expects</td>
    </tr>
    <tr>
      <td><code>401</code></td>
      <td>Missing, expired, or invalid access token (<code>WWW-Authenticate: Bearer</code> is returned)</td>
    </tr>
    <tr>
      <td><code>403</code></td>
      <td>The token lacks the required scope, or is bound to a different account</td>
    </tr>
    <tr>
      <td><code>404</code></td>
      <td>The resource or account does not exist, or is not accessible to your token</td>
    </tr>
    <tr>
      <td><code>409</code></td>
      <td>The request is valid but the record's current state forbids it (<code>description</code> says why), or a request with the same <code>Idempotency-Key</code> is still running</td>
    </tr>
    <tr>
      <td><code>422</code></td>
      <td>The request body failed validation (<code>description</code> lists the reasons), or an <code>Idempotency-Key</code> was reused with a different request</td>
    </tr>
    <tr>
      <td><code>429</code></td>
      <td>The token's rate limit is spent (<code>Retry-After</code> gives the seconds to wait) — see <a href="#rate-limits">Rate limits</a></td>
    </tr>
  </tbody>
</table>
