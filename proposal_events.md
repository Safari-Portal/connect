# Proposal events

An itinerary is made of **events**: flights, transportation, accommodations, activities, areas
and information pages, each on a day or a range of days. These endpoints list, read, add,
change and delete them one event per request.

Events belong to **v3 itineraries on the Calendar Builder**. A lookbook has no events: its list
is empty and writes answer `422`. A Classic Builder itinerary answers `422` to every action,
reads included, because its events are not available through the API. Itineraries created
through [Proposals](proposals.md#create-a-proposal) are on the Calendar Builder.

You see an event when you can see its proposal (the same rules as [Proposals](proposals.md)).
Writes also need permission to edit the proposal. An `{account_id}` you are not an agent member
of, or a proposal or event you cannot see, returns `404`; a token bound to another account
returns `403`.

Edits change the draft. A Calendar Builder board open on the itinerary updates at once; a
builder open on the itinerary's pages shows a notice to reload. Travellers see the change only
after you [publish the proposal](proposals.md#publish-a-proposal).

## The event object

```json
{
  "id": "4819263",
  "proposal_id": "727636",
  "kind": "activity",
  "title": "Game drive in the Masai Mara",
  "start_date": "2026-11-23",
  "end_date": "2026-11-23",
  "display_settings": { "mode": "content_on_start_day_with_daily_summary" },
  "data": {
    "start_time": "06:30",
    "end_time": "10:00",
    "activity_type": "Game drive",
    "confirmation_number": "GD-1182",
    "supplier_name": "Mara Safaris",
    "booked_via_name": null,
    "address": null,
    "inclusions": "Park fees, picnic breakfast",
    "exclusions": null,
    "contacts_mode": "list",
    "contacts": [],
    "manual_contact": null
  },
  "content_id": "cp_8xK2mQ",
  "content_customized": false,
  "created_at": "2026-11-10T11:40:02.114-05:00",
  "updated_at": "2026-11-10T11:40:02.114-05:00"
}
```

### Event object fields

| Field                | Type              | Description                                                                                          |
| -------------------- | ----------------- | ---------------------------------------------------------------------------------------------------- |
| `id`                 | string            | Unique identifier for the event                                                                      |
| `proposal_id`        | string            | ID of the itinerary the event belongs to                                                             |
| `kind`               | string            | `flight`, `transportation`, `accommodation`, `activity`, `area` or `information`                     |
| `title`              | string \| null    | The event's title                                                                                    |
| `start_date`         | string            | First day (`YYYY-MM-DD`)                                                                             |
| `end_date`           | string            | Last day (`YYYY-MM-DD`); the same as `start_date` for a one-day event                                |
| `display_settings`   | object            | How the event is shown across its days: `{ "mode": … }`; see [Display mode](#display-mode)            |
| `data`               | object            | The fields of the event's `kind`; see [Event data](#event-data). Empty for an `area` or `information` event |
| `content_id`         | string \| null    | The Content Library page on the event, as [`GET /contents`](contents.md#list-content-pages) names it (`cp_…`); `null` when it has none |
| `content_customized` | boolean           | Whether the page was edited inside this proposal. Swapping or clearing the page would drop those edits |
| `created_at`         | string (ISO 8601) | When the event was created                                                                           |
| `updated_at`         | string (ISO 8601) | When the event was last updated                                                                      |

What a `GET` returns can be sent back as a `PATCH`.

### Display mode

`display_settings.mode` says how an event that spans several days is shown. Each kind takes
some of these, and falls back to its default when you send none. `multi_day_page` fits only an
event of several days; a single day takes the next mode listed:

| Kind                       | Modes                                                                                     |
| -------------------------- | ----------------------------------------------------------------------------------------- |
| `activity`, `information`  | `multi_day_page` (default on a multi-day event), `content_on_start_day_with_daily_summary`                      |
| `accommodation`            | `multi_day_page` (default on a multi-day event), `check_in_out_only`, `check_in_overnights_check_out`           |
| `flight`, `transportation` | `content_on_start_day_with_daily_summary`                                                  |
| `area`                     | `arrival_day_only` (default), `multi_day_page`                                             |

An event shown day by day (any mode but `multi_day_page`) covers at most **180 days**.

## Event data

The fields in `data` depend on the event's `kind`. A field left out of a create keeps its
default; an `area` or `information` event has no `data`. Times are `HH:MM` (24-hour), except
a flight's `departure_time`, `arrival_time`, `new_departure_time` and `new_arrival_time`, which
are `YYYY-MM-DDTHH:MM`. A value of the wrong type is a `422` naming the field.

### Activity

| Field                 | Type           | Description                                      |
| --------------------- | -------------- | ------------------------------------------------ |
| `start_time`          | string \| null | `HH:MM`                                          |
| `end_time`            | string \| null | `HH:MM`                                          |
| `activity_type`       | string \| null |                                                  |
| `confirmation_number` | string \| null |                                                  |
| `supplier_name`       | string \| null |                                                  |
| `booked_via_name`     | string \| null |                                                  |
| `address`             | string \| null |                                                  |
| `inclusions`          | string \| null |                                                  |
| `exclusions`          | string \| null |                                                  |
| `contacts_mode`       | string \| null | `list` or `manual`: which of `contacts` and `manual_contact` is open |
| `contacts`            | array          | Contacts, see [Contacts](#contacts)              |
| `manual_contact`      | object \| null | A contact typed in, see [Contacts](#contacts)    |

### Accommodation

| Field                           | Type            | Description                                              |
| ------------------------------- | --------------- | -------------------------------------------------------- |
| `is_alternative`                | boolean \| null | Whether this is an alternative to another stay           |
| `room_basis`                    | string \| null  |                                                          |
| `confirmation_number`           | string \| null  |                                                          |
| `check_in`                      | string \| null  | `HH:MM`                                                  |
| `check_out`                     | string \| null  | `HH:MM`                                                  |
| `different_rooms_per_travelers` | boolean \| null | Whether `roomings` assign rooms per traveller            |
| `policies_note`                 | string \| null  |                                                          |
| `amenities_note`                | string \| null  |                                                          |
| `standard_check_in_time`        | string \| null  | `HH:MM`                                                  |
| `standard_check_out_time`       | string \| null  | `HH:MM`                                                  |
| `inclusions`                    | string \| null  |                                                          |
| `exclusions`                    | string \| null  |                                                          |
| `rooms`                         | array           | See [Rooms](#rooms)                                      |
| `roomings`                      | array           | See [Roomings](#roomings)                                |
| `contacts_mode`                 | string \| null  | `list` or `manual`                                       |
| `contacts`                      | array           | See [Contacts](#contacts)                                |
| `manual_contact`                | object \| null  | See [Contacts](#contacts)                                |

#### Rooms

A row per room type and bedding.

| Field               | Type            | Description         |
| ------------------- | --------------- | ------------------- |
| `uuid`              | string \| null  | Identifies the room |
| `name`              | string \| null  |                     |
| `count`             | integer \| null | Number of rooms     |
| `bed_configuration` | string \| null  |                     |

#### Roomings

| Field                 | Type           | Description                                   |
| --------------------- | -------------- | --------------------------------------------- |
| `bed_configuration`   | string \| null |                                               |
| `overridden`          | boolean \| null | Whether the room keeps its own `room_basis`, `confirmation_number`, `check_in` and `check_out`; otherwise it takes the stay's |
| `room_basis`          | string \| null |                                               |
| `confirmation_number` | string \| null |                                               |
| `check_in`            | string \| null | `HH:MM`                                       |
| `check_out`           | string \| null | `HH:MM`                                       |
| `special_notes`       | string \| null |                                               |
| `room`                | object \| null | `{ uuid, name }` of the room                  |
| `travelers`           | array          | `{ id, name }` of each traveller              |

### Transportation

| Field                    | Type           | Description                                                   |
| ------------------------ | -------------- | ------------------------------------------------------------- |
| `transportation_type`    | string \| null | `transfer`, `train`, `rental_car` or `other`; anything else is a `422` |
| `departure_time`         | string \| null | `HH:MM`                                                       |
| `arrival_time`           | string \| null | `HH:MM`                                                       |
| `departure_from`         | string \| null |                                                               |
| `arrival_to`             | string \| null |                                                               |
| `duration`               | string \| null |                                                               |
| `vehicle_type`           | string \| null |                                                               |
| `confirmation_number`    | string \| null |                                                               |
| `train_type`             | string \| null |                                                               |
| `train_number`           | string \| null |                                                               |
| `coach_number`           | string \| null |                                                               |
| `seats`                  | string \| null |                                                               |
| `service_class`          | string \| null |                                                               |
| `vehicle_number`         | string \| null |                                                               |
| `rental_company_name`    | string \| null |                                                               |
| `rental_company_address` | string \| null |                                                               |
| `provider`               | string \| null |                                                               |
| `booked_by`              | string \| null |                                                               |
| `contacts_mode`          | string \| null | `list` or `manual`                                            |
| `contacts`               | array          | See [Contacts](#contacts)                                     |
| `manual_contact`         | object \| null | See [Contacts](#contacts)                                     |

Fields that do not belong to the chosen `transportation_type` are cleared on save.

### Flight

| Field                   | Type            | Description                                                          |
| ----------------------- | --------------- | -------------------------------------------------------------------- |
| `from_fs_service`       | boolean \| null | A flight picked from the flight search. It then needs `flight_number`, `departure_time` and `arrival_time`, else `422` |
| `flight_date`           | string \| null  |                                                                      |
| `flight_number`         | string \| null  |                                                                      |
| `departure_time`        | string \| null  | `YYYY-MM-DDTHH:MM`                                                   |
| `arrival_time`          | string \| null  | `YYYY-MM-DDTHH:MM`                                                   |
| `cancelled`             | boolean \| null |                                                                      |
| `new_departure_time`    | string \| null  | `YYYY-MM-DDTHH:MM`                                                   |
| `new_arrival_time`      | string \| null  | `YYYY-MM-DDTHH:MM`                                                   |
| `departure_terminal`    | string \| null  |                                                                      |
| `arrival_terminal`      | string \| null  |                                                                      |
| `seat_numbers`          | string \| null  |                                                                      |
| `cabin_class`           | string \| null  |                                                                      |
| `record_locator`        | string \| null  |                                                                      |
| `manual_departure_date` | string \| null  |                                                                      |
| `manual_arrival_date`   | string \| null  |                                                                      |
| `manual_departure_time` | string \| null  | `HH:MM`                                                              |
| `manual_arrival_time`   | string \| null  | `HH:MM`                                                              |
| `manual_departure_from` | string \| null  |                                                                      |
| `manual_arrival_to`     | string \| null  |                                                                      |
| `manual_airline`        | string \| null  |                                                                      |
| `manual_duration`       | string \| null  |                                                                      |
| `booked_by`             | string \| null  |                                                                      |
| `confirmation_number`   | string \| null  |                                                                      |
| `airline`               | object \| null  | `{ id, active, fs_code, name }`                                      |
| `departure_airport`     | object \| null  | `{ id, active, city, city_code, country_name, fs_code, name, utc_offset_hours }` |
| `arrival_airport`       | object \| null  | The same fields as `departure_airport`                               |

### Contacts

Activity, accommodation and transportation events carry contacts on two tabs, as the builder
does: `contacts_mode` `list` uses `contacts`, `manual` uses `manual_contact`. Send only the
open tab: the other one filled is a `422`.

| Field     | Type           | Description                                                   |
| --------- | -------------- | ------------------------------------------------------------- |
| `name`    | string \| null |                                                               |
| `email`   | string \| null |                                                               |
| `address` | string \| null |                                                               |
| `website` | string \| null |                                                               |
| `phone`   | string \| null |                                                               |
| `role`    | string \| null | Items of `contacts` only; `manual_contact` has no `role`      |

## Scopes

| Scope         | Endpoints                                 |
| ------------- | ----------------------------------------- |
| `files:read`  | List, Retrieve                            |
| `files:write` | Add, Change, Delete, Set page, Clear page |

Events reuse the [Files](files.md) scopes. A token holding `files:write` but not `files:read`
may add and change an event; the response then carries only its `id`.

Writing events is enabled per account, as for [proposals](proposals.md#scopes). On an account
without it, these requests answer `403`.

## Endpoints

| Method   | Path                                                            | Scope         | Description                 |
| -------- | --------------------------------------------------------------- | ------------- | --------------------------- |
| `GET`    | `/acc/{account_id}/proposals/{proposal_id}/events`              | `files:read`  | List an itinerary's events  |
| `GET`    | `/acc/{account_id}/proposals/{proposal_id}/events/{id}`         | `files:read`  | Retrieve a single event     |
| `POST`   | `/acc/{account_id}/proposals/{proposal_id}/events`              | `files:write` | Add an event                |
| `PATCH`  | `/acc/{account_id}/proposals/{proposal_id}/events/{id}`         | `files:write` | Change an event             |
| `DELETE` | `/acc/{account_id}/proposals/{proposal_id}/events/{id}`         | `files:write` | Delete an event             |
| `PUT`    | `/acc/{account_id}/proposals/{proposal_id}/events/{id}/content` | `files:write` | Set or swap an event's page |
| `DELETE` | `/acc/{account_id}/proposals/{proposal_id}/events/{id}/content` | `files:write` | Clear an event's page       |

## List an itinerary's events

```
GET /acc/{account_id}/proposals/{proposal_id}/events
```

Requires `files:read`. Lists the itinerary's events in date order. A lookbook has none, so its
list is empty. The list is paged: [pagination](README.md#pagination).

| Query param | Description                                   |
| ----------- | --------------------------------------------- |
| `page`      | Page number (default `1`)                     |
| `limit`     | Items per page (default `25`, maximum `100`)  |

```bash
curl "https://connect.safariportal.dev/acc/{account_id}/proposals/{proposal_id}/events" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**: `data` is an array of [event objects](#the-event-object), with `meta`
as in [pagination](README.md#pagination).

| Status | When                                                                                                   |
| ------ | ------------------------------------------------------------------------------------------------------ |
| `403`  | The token lacks `files:read` or is bound to another account                                            |
| `404`  | An unknown or deleted proposal, one on a file you cannot see, or you are not an agent member of `{account_id}` |
| `422`  | A Classic Builder itinerary: `a Classic Builder itinerary's events are not available through the API`  |

## Retrieve a single event

```
GET /acc/{account_id}/proposals/{proposal_id}/events/{id}
```

Requires `files:read`.

```bash
curl "https://connect.safariportal.dev/acc/{account_id}/proposals/{proposal_id}/events/{id}" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**: `{ "data": <event object> }`.

| Status | When                                                                                            |
| ------ | ----------------------------------------------------------------------------------------------- |
| `403`  | As for [List](#list-an-itinerarys-events)                                                       |
| `404`  | As for List, or an event that is not on this proposal                                           |
| `422`  | A Classic Builder itinerary                                                                     |

## Add an event

```
POST /acc/{account_id}/proposals/{proposal_id}/events
```

Requires `files:write` and permission to edit the proposal. Adds one event, as the builder's
new-event form does. Send an `Idempotency-Key` header to make a retry safe, see
[Idempotent requests](README.md#idempotent-requests). The body is wrapped in an `event` object.

| Field              | Type           | Description                                                                              |
| ------------------ | -------------- | ---------------------------------------------------------------------------------------- |
| `kind`             | string         | **Required.** `flight`, `transportation`, `accommodation`, `activity`, `area` or `information` |
| `start_date`       | string         | **Required.** `YYYY-MM-DD`                                                               |
| `end_date`         | string         | `YYYY-MM-DD`, on or after `start_date`. Defaults to `start_date`                         |
| `title`            | string \| null | The event's title                                                                        |
| `display_settings` | object         | `{ "mode": … }`, see [Display mode](#display-mode). Defaults to the kind's default mode  |
| `data`             | object         | The fields of the `kind`, see [Event data](#event-data)                                  |
| `content_id`       | string \| null | A Content Library page to put on the event, an id from [`GET /contents`](contents.md#list-content-pages). Blank means no page |

A field the endpoint does not know is ignored. One event shown day by day covers at most 180
days. A page must fit the event's kind: an accommodation takes property or miscellaneous
pages.

```bash
curl -X POST "https://connect.safariportal.dev/acc/{account_id}/proposals/{proposal_id}/events" \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: 0b8f4c1e-6d2a-4f57-8a3e-91c7d5e2b4a6" \
  -d '{ "event": { "kind": "activity", "title": "Game drive in the Masai Mara", "start_date": "2026-11-23", "data": { "start_time": "06:30", "end_time": "10:00" } } }'
```

**Response `201`**: `{ "data": <event object> }`. A token without `files:read` gets just
`{ "data": { "id": "…" } }`.

| Status | When                                                                                                   |
| ------ | ------------------------------------------------------------------------------------------------------ |
| `400`  | `event` is missing, empty or not an object; the body is not valid JSON                                 |
| `403`  | The token lacks `files:write`, is bound to another account, the account has no proposal writes through the API, or you may not edit this proposal       |
| `404`  | An unknown or deleted proposal, one on a file you cannot see, or you are not an agent member of `{account_id}` |
| `409`  | A request with the same `Idempotency-Key` is still running                                             |
| `422`  | A lookbook (`a lookbook takes no events`) or a Classic Builder itinerary; an unknown `kind`; a missing or malformed date, or `end_date` before `start_date`; a day-by-day event over 180 days; a `data` field of the wrong type or a bad time; a `content_id` that is not text, not a page in this account's Content Library, or does not fit the kind |

A `422` carries the message in `description`, with no `events[i]:` prefix.

## Change an event

```
PATCH /acc/{account_id}/proposals/{proposal_id}/events/{id}
```

Requires `files:write` and permission to edit the proposal. Send only what changes, in an
`event` object, with at least one field; the rest keep their values.

- **Top-level fields** (`kind`, `title`, `start_date`, `end_date`): left out is kept. `title`
  is written only when sent.
- **Inside `data` and `display_settings`**: a key sent replaces, a key sent as `null` clears,
  and a key left out is kept. `data: null` or `display_settings: null` changes nothing.
- **Moving an event**: send both `start_date` and `end_date`.
- **Changing `kind`**: the event's current `data` is re-checked against the new kind and what
  the new kind has no field for is dropped. The display mode falls back to the new kind's
  default unless you send one.
- **Switching `contacts_mode`**: the contacts of the tab you close are dropped.
- **`content_id`**: it cannot be changed here; use [Set an event's page](#set-an-events-page).
  Send back the one a `GET` shows (or blank when the event has none) and it is ignored; any
  other is a `422` with `source: content_id`.
- **The 180-day limit** on a day-by-day event is checked only when the dates, `display_settings`
  or `kind` change, so an event the builder made longer can still be renamed.

```bash
curl -X PATCH "https://connect.safariportal.dev/acc/{account_id}/proposals/{proposal_id}/events/{id}" \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{ "event": { "title": "Sunrise game drive", "data": { "start_time": "06:00", "supplier_name": null } } }'
```

**Response `200`**: `{ "data": <event object> }`, or just `{ "data": { "id": "…" } }` for a
token without `files:read`.

| Status | When                                                                                                   |
| ------ | ------------------------------------------------------------------------------------------------------ |
| `400`  | `event` is missing, empty or not an object; the body is not valid JSON                                 |
| `403`  | As for [Add](#add-an-event); checked before the `422`s                                                 |
| `404`  | As for [Add](#add-an-event), or an event that is not on this proposal                                  |
| `422`  | A lookbook or a Classic Builder itinerary; a `content_id` other than the event's own (`source` names it); the validation errors of [Add](#add-an-event), applied to the event as changed |

## Delete an event

```
DELETE /acc/{account_id}/proposals/{proposal_id}/events/{id}
```

Requires `files:write` and permission to edit the proposal. Removes the event from the
itinerary's draft. Travellers see it gone once you [publish](proposals.md#publish-a-proposal).

```bash
curl -X DELETE "https://connect.safariportal.dev/acc/{account_id}/proposals/{proposal_id}/events/{id}" \
  -H "Authorization: Bearer <access_token>"
```

**Response `204`** with no body.

| Status | When                                                                      |
| ------ | ------------------------------------------------------------------------- |
| `403`  | As for [Add](#add-an-event)                                               |
| `404`  | As for [Change](#change-an-event)                                         |
| `422`  | A lookbook or a Classic Builder itinerary                                 |

## Set an event's page

```
PUT /acc/{account_id}/proposals/{proposal_id}/events/{id}/content
```

Requires `files:write` and permission to edit the proposal. Puts a Content Library page on the
event, or swaps the one it has, as picking a page in the builder does. The event's other fields
are kept, and the page's event preset is not applied: send them with
[Change an event](#change-an-event) if you want them.

- **The same page** as the event has changes nothing.
- **A page edited inside the proposal** (`content_customized: true`) loses those edits when it is
  swapped. The request is then a `409` unless `content` carries
  `"discard_customized_content": true`.
- **An event with no page** takes the new one with no question, as in the builder. Text typed
  into its body inside the proposal is replaced by the page.

```bash
curl -X PUT "https://connect.safariportal.dev/acc/{account_id}/proposals/{proposal_id}/events/{id}/content" \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{ "content": { "content_id": "cp_8xK2mQ" } }'
```

**Response `200`**: `{ "data": <event object> }`, or just `{ "data": { "id": "…" } }` for a
token without `files:read`.

| Status | When                                                                                                                                                       |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `400`  | `content` or `content.content_id` is missing or blank, or `content` is not an object                                                                       |
| `403`  | As for [Add](#add-an-event); checked before the `422`s                                                                                                     |
| `404`  | As for [Add](#add-an-event), or an event that is not on this proposal                                                                                      |
| `409`  | The event is `content_customized`, the page changes, and `discard_customized_content` is not `true`                                                        |
| `422`  | A lookbook or a Classic Builder itinerary; a `content_id` that is not text, not a page in this account's Content Library, or does not fit the event's kind |

## Clear an event's page

```
DELETE /acc/{account_id}/proposals/{proposal_id}/events/{id}/content
```

Requires `files:write` and permission to edit the proposal. Takes the page off the event; an
event with no page is left as it is. A page edited inside the proposal is a `409` unless the
request adds `?discard_customized_content=true`.

```bash
curl -X DELETE "https://connect.safariportal.dev/acc/{account_id}/proposals/{proposal_id}/events/{id}/content?discard_customized_content=true" \
  -H "Authorization: Bearer <access_token>"
```

**Response `204`** with no body.

| Status | When                                                                             |
| ------ | -------------------------------------------------------------------------------- |
| `403`  | As for [Add](#add-an-event)                                                      |
| `404`  | As for [Add](#add-an-event), or an event that is not on this proposal            |
| `409`  | The event is `content_customized` and `discard_customized_content` is not `true` |
| `422`  | A lookbook or a Classic Builder itinerary                                        |

See [Errors](README.md#errors) and [Pagination](README.md#pagination) in the README for
shared conventions.
