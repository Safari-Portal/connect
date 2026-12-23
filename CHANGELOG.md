# Changelog

Changes to the Connect API from 2 December 2026 on, newest first, each under the day it
reached production.

The API is still in active development, so a change can ship without a deprecation
period. Breaking changes are marked **Breaking**: an integration built on the earlier
behavior needs to change.

## 2026-12-23

- Invoices carry `public_url`, the page where the client views and pays the invoice, in both
  [List invoices](invoices.md#list-invoices) and [Retrieve an invoice](invoices.md#retrieve-an-invoice).
  The link does not expire.
- [List files](files.md#list-files) with no filter orders files of the same name by id, so they no
  longer repeat or go missing between pages.

## 2026-12-21

- **Breaking:** Creating, changing and publishing proposals, and adding, changing and deleting
  an itinerary's events and their pages, are enabled per account. On an account without them
  these requests answer `403`. Accounts using the API today keep them. Reading is unchanged.
  See [Proposals](proposals.md#scopes).
- Listing contents with a `q` that holds characters such as « », ‹ ›, ’, © or ® no longer fails
  with a 500.

## 2026-12-18

- The [Webhooks](webhooks.md) guide lists which API requests send which events, and what
  `data` each event type carries. Files, Contacts, Tasks, Invoices, Expenses and Form
  Submissions link to their events. What is sent has not changed.
- **Breaking:** An accommodation event's `data` holds its bedding and rooms per room:
  - `bed_configuration` moves from the top level of `data` to each row of `rooms`, which is
    now a row per room type and bedding. A top-level `bed_configuration` is ignored.
  - Each of `roomings` names one `room` (`{ uuid, name }`) in place of its `rooms` array,
    which is ignored when sent.
  - Each of `roomings` has `overridden`: `false`, the default, takes the stay's `room_basis`,
    `confirmation_number`, `check_in` and `check_out`; `true` keeps the room's own.
  See [Accommodation](proposal_events.md#accommodation).
- An event's Content Library page can be set, swapped and cleared with
  `PUT` and `DELETE /proposals/{proposal_id}/events/{id}/content` (`files:write`). Swapping or
  clearing a page edited inside the proposal answers 409 unless the request sends
  `discard_customized_content: true`. See [Set an event's page](proposal_events.md#set-an-events-page).
- `GET /files` sorts by when a File's proposals, V2 itineraries and lookbooks, the Travel
  Dashboards that show them, or those dashboards' content pages last changed, with
  `order=last_modified-desc` or `order=last_modified-asc`. Files with none come last both
  ways.

## 2026-12-17

- An itinerary's events can be listed, read, added, changed and deleted, one event per request,
  under `/proposals/{proposal_id}/events`. Reads need `files:read` and writes `files:write`;
  adding takes `Idempotency-Key`. Classic Builder itineraries answer 422. See
  [Proposal events](proposal_events.md).
- Proposals can be changed and published. `PATCH /proposals/{id}` changes `title`,
  `prepared_for` and `subheadline`; `POST /proposals/{id}/publication` publishes the draft,
  as the builder's Publish button does, at most ten times a minute per token. Both need
  `files:write`. See [Update a proposal](proposals.md#update-a-proposal) and
  [Publish a proposal](proposals.md#publish-a-proposal).
- Proposal objects carry `published` and `last_published_at`.
- Updating a file accepts the sales consultants, partner agents, trip leaders and suppliers
  already on it, so a file read with `GET` can be sent back with one more person. A sales
  consultant deactivated in the app, or a partner agent on the file that is not one of the
  account's partner agents, no longer makes the update fail with a 422. New people still have
  to meet the rules for each list.
- Webhooks announce a file's changes: `file.updated` (with `data.changed` naming the fields),
  `file.status_changed`, `file.stage_changed`, `file.consultant_changed`, `file.travelers_changed`,
  `file.deleted` and `file.restored`. `file.travelers_changed` needs `contacts:read` as well as
  `files:read`. Endpoints set to All events receive them from now on; ignore types you don't
  handle. The Events API lists them too, and its `type` filter accepts them. An event's
  `request` is also set when your app changed or deleted the file. See
  [Webhooks](webhooks.md#events).
- **Breaking:** Webhook endpoints no longer have an **All events** option: each endpoint lists
  the event types it receives. Endpoints that had All events now list every type there is today,
  the file change events above included. A type added later reaches an endpoint once you tick it
  in its settings.

## 2026-12-16

- Invoice and expense payments carry `amount_gross`, `fees` and `amount_net`, with the
  `settlement_currency` they are in, which can differ from the payment's `currency`. They
  are `null` until the payment settles. `amount` is unchanged: it is still the amount billed
  (or, on an expense, the amount to pay).

## 2026-12-03

- **Breaking:** `GET /files` answers `400 Invalid filter` for a filter it cannot read, such
  as an unknown `scope` or `priorities` value, a `stage_id` that is not an id or
  `Uncategorized`, or an id list holding something other than ids. It used to read such a
  filter loosely or drop it, answering with a list other than the one asked for, and an
  unknown `scope` failed with a `500`. The error's `source` names the param.

## 2026-12-02

- **Breaking:** Itineraries and lookbooks are read through one resource, `/proposals`.
  `GET /proposals` lists both, drafts included, with a `kind` on each row, and filters by
  `file_id`, `kind`, `published` and `country_codes`. `GET /proposals/{id}` returns either
  kind. `/proposals` returns v3 itineraries and lookbooks only: v2 ones are no longer
  readable through the API. The `/itineraries` and `/lookbooks` paths, and the file-scoped
  `/files/{id}/itineraries` and `/files/{id}/lookbooks` paths, are removed and answer
  `404`. To list published lookbooks as `GET /lookbooks` did, send
  `kind=lookbook&published=true`. See [Moving from the old paths](proposals.md#moving-from-the-old-paths).
- **Breaking:** `POST /itineraries` is removed. `POST /proposals` creates an itinerary
  (`kind: itinerary`) or a lookbook (`kind: lookbook`), with the fields inside a `proposal`
  object. It creates an empty itinerary: `events` is not accepted and is ignored if sent.
  See [Create a proposal](proposals.md#create-a-proposal).
- **Breaking:** Content pages are identified by their `cp_…` id, the same one their public
  URL carries. `GET /contents` returns it as each row's `id`, and `GET /contents/{id}` takes
  it. The earlier numeric ids answer `404`: list the pages again to get the new ids. See
  [Contents](contents.md).
