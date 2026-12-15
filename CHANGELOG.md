# Changelog

Changes to the Connect API from 2 December 2026 on, newest first, each under the day it
reached production.

The API is still in active development, so a change can ship without a deprecation
period. Breaking changes are marked **Breaking**: an integration built on the earlier
behavior needs to change.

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
