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
      <td>Unique identifier for the event</td>
    </tr>
    <tr>
      <td><code>proposal_id</code></td>
      <td>string</td>
      <td>ID of the itinerary the event belongs to</td>
    </tr>
    <tr>
      <td><code>kind</code></td>
      <td>string</td>
      <td><code>flight</code>, <code>transportation</code>, <code>accommodation</code>, <code>activity</code>, <code>area</code> or <code>information</code></td>
    </tr>
    <tr>
      <td><code>title</code></td>
      <td>string | null</td>
      <td>The event's title</td>
    </tr>
    <tr>
      <td><code>start_date</code></td>
      <td>string</td>
      <td>First day (<code>YYYY-MM-DD</code>)</td>
    </tr>
    <tr>
      <td><code>end_date</code></td>
      <td>string</td>
      <td>Last day (<code>YYYY-MM-DD</code>); the same as <code>start_date</code> for a one-day event</td>
    </tr>
    <tr>
      <td><code>display_settings</code></td>
      <td>object</td>
      <td>How the event is shown across its days: <code>{ &quot;mode&quot;: … }</code>; see <a href="#display-mode">Display mode</a></td>
    </tr>
    <tr>
      <td><code>data</code></td>
      <td>object</td>
      <td>The fields of the event's <code>kind</code>; see <a href="#event-data">Event data</a>. Empty for an <code>area</code> or <code>information</code> event</td>
    </tr>
    <tr>
      <td><code>content_id</code></td>
      <td>string | null</td>
      <td>The Content Library page on the event, as <a href="contents.md#list-content-pages"><code>GET /contents</code></a> names it (<code>cp_…</code>); <code>null</code> when it has none</td>
    </tr>
    <tr>
      <td><code>content_customized</code></td>
      <td>boolean</td>
      <td>Whether the page was edited inside this proposal. Swapping or clearing the page would drop those edits</td>
    </tr>
    <tr>
      <td><code>created_at</code></td>
      <td>string (ISO 8601)</td>
      <td>When the event was created</td>
    </tr>
    <tr>
      <td><code>updated_at</code></td>
      <td>string (ISO 8601)</td>
      <td>When the event was last updated</td>
    </tr>
  </tbody>
</table>

What a `GET` returns can be sent back as a `PATCH`.

### Display mode

`display_settings.mode` says how an event that spans several days is shown. Each kind takes
some of these, and falls back to its default when you send none. `multi_day_page` fits only an
event of several days; a single day takes the next mode listed:

<table>
  <thead>
    <tr>
      <th>Kind</th>
      <th width="100%">Modes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>activity</code>, <code>information</code></td>
      <td><code>multi_day_page</code> (default on a multi-day event), <code>content_on_start_day_with_daily_summary</code></td>
    </tr>
    <tr>
      <td><code>accommodation</code></td>
      <td><code>multi_day_page</code> (default on a multi-day event), <code>check_in_out_only</code>, <code>check_in_overnights_check_out</code></td>
    </tr>
    <tr>
      <td><code>flight</code>, <code>transportation</code></td>
      <td><code>content_on_start_day_with_daily_summary</code></td>
    </tr>
    <tr>
      <td><code>area</code></td>
      <td><code>arrival_day_only</code> (default), <code>multi_day_page</code></td>
    </tr>
  </tbody>
</table>

An event shown day by day (any mode but `multi_day_page`) covers at most **180 days**.

## Event data

The fields in `data` depend on the event's `kind`. A field left out of a create keeps its
default; an `area` or `information` event has no `data`. Times are `HH:MM` (24-hour), except
a flight's `departure_time`, `arrival_time`, `new_departure_time` and `new_arrival_time`, which
are `YYYY-MM-DDTHH:MM`. A value of the wrong type is a `422` naming the field.

### Activity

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
      <td><code>start_time</code></td>
      <td>string | null</td>
      <td><code>HH:MM</code></td>
    </tr>
    <tr>
      <td><code>end_time</code></td>
      <td>string | null</td>
      <td><code>HH:MM</code></td>
    </tr>
    <tr>
      <td><code>activity_type</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>confirmation_number</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>supplier_name</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>booked_via_name</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>address</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>inclusions</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>exclusions</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>contacts_mode</code></td>
      <td>string | null</td>
      <td><code>list</code> or <code>manual</code>: which of <code>contacts</code> and <code>manual_contact</code> is open</td>
    </tr>
    <tr>
      <td><code>contacts</code></td>
      <td>array</td>
      <td>Contacts, see <a href="#contacts">Contacts</a></td>
    </tr>
    <tr>
      <td><code>manual_contact</code></td>
      <td>object | null</td>
      <td>A contact typed in, see <a href="#contacts">Contacts</a></td>
    </tr>
  </tbody>
</table>

### Accommodation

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
      <td><code>is_alternative</code></td>
      <td>boolean | null</td>
      <td>Whether this is an alternative to another stay</td>
    </tr>
    <tr>
      <td><code>bed_configuration</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>room_basis</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>confirmation_number</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>check_in</code></td>
      <td>string | null</td>
      <td><code>HH:MM</code></td>
    </tr>
    <tr>
      <td><code>check_out</code></td>
      <td>string | null</td>
      <td><code>HH:MM</code></td>
    </tr>
    <tr>
      <td><code>different_rooms_per_travelers</code></td>
      <td>boolean | null</td>
      <td>Whether <code>roomings</code> assign rooms per traveller</td>
    </tr>
    <tr>
      <td><code>policies_note</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>amenities_note</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>standard_check_in_time</code></td>
      <td>string | null</td>
      <td><code>HH:MM</code></td>
    </tr>
    <tr>
      <td><code>standard_check_out_time</code></td>
      <td>string | null</td>
      <td><code>HH:MM</code></td>
    </tr>
    <tr>
      <td><code>inclusions</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>exclusions</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>rooms</code></td>
      <td>array</td>
      <td>See <a href="#rooms">Rooms</a></td>
    </tr>
    <tr>
      <td><code>roomings</code></td>
      <td>array</td>
      <td>See <a href="#roomings">Roomings</a></td>
    </tr>
    <tr>
      <td><code>contacts_mode</code></td>
      <td>string | null</td>
      <td><code>list</code> or <code>manual</code></td>
    </tr>
    <tr>
      <td><code>contacts</code></td>
      <td>array</td>
      <td>See <a href="#contacts">Contacts</a></td>
    </tr>
    <tr>
      <td><code>manual_contact</code></td>
      <td>object | null</td>
      <td>See <a href="#contacts">Contacts</a></td>
    </tr>
  </tbody>
</table>

#### Rooms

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
      <td><code>uuid</code></td>
      <td>string | null</td>
      <td>Identifies the room</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>count</code></td>
      <td>integer | null</td>
      <td>Number of rooms</td>
    </tr>
  </tbody>
</table>

#### Roomings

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
      <td><code>bed_configuration</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>room_basis</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>confirmation_number</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>check_in</code></td>
      <td>string | null</td>
      <td><code>HH:MM</code></td>
    </tr>
    <tr>
      <td><code>check_out</code></td>
      <td>string | null</td>
      <td><code>HH:MM</code></td>
    </tr>
    <tr>
      <td><code>special_notes</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>rooms</code></td>
      <td>array</td>
      <td>As <a href="#rooms">Rooms</a></td>
    </tr>
    <tr>
      <td><code>travelers</code></td>
      <td>array</td>
      <td><code>{ id, name }</code> of each traveller</td>
    </tr>
  </tbody>
</table>

### Transportation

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
      <td><code>transportation_type</code></td>
      <td>string | null</td>
      <td><code>transfer</code>, <code>train</code>, <code>rental_car</code> or <code>other</code>; anything else is a <code>422</code></td>
    </tr>
    <tr>
      <td><code>departure_time</code></td>
      <td>string | null</td>
      <td><code>HH:MM</code></td>
    </tr>
    <tr>
      <td><code>arrival_time</code></td>
      <td>string | null</td>
      <td><code>HH:MM</code></td>
    </tr>
    <tr>
      <td><code>departure_from</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>arrival_to</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>duration</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>vehicle_type</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>confirmation_number</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>train_type</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>train_number</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>coach_number</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>seats</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>service_class</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>vehicle_number</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>rental_company_name</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>rental_company_address</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>provider</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>booked_by</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>contacts_mode</code></td>
      <td>string | null</td>
      <td><code>list</code> or <code>manual</code></td>
    </tr>
    <tr>
      <td><code>contacts</code></td>
      <td>array</td>
      <td>See <a href="#contacts">Contacts</a></td>
    </tr>
    <tr>
      <td><code>manual_contact</code></td>
      <td>object | null</td>
      <td>See <a href="#contacts">Contacts</a></td>
    </tr>
  </tbody>
</table>

Fields that do not belong to the chosen `transportation_type` are cleared on save.

### Flight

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
      <td><code>from_fs_service</code></td>
      <td>boolean | null</td>
      <td>A flight picked from the flight search. It then needs <code>flight_number</code>, <code>departure_time</code> and <code>arrival_time</code>, else <code>422</code></td>
    </tr>
    <tr>
      <td><code>flight_date</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>flight_number</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>departure_time</code></td>
      <td>string | null</td>
      <td><code>YYYY-MM-DDTHH:MM</code></td>
    </tr>
    <tr>
      <td><code>arrival_time</code></td>
      <td>string | null</td>
      <td><code>YYYY-MM-DDTHH:MM</code></td>
    </tr>
    <tr>
      <td><code>cancelled</code></td>
      <td>boolean | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>new_departure_time</code></td>
      <td>string | null</td>
      <td><code>YYYY-MM-DDTHH:MM</code></td>
    </tr>
    <tr>
      <td><code>new_arrival_time</code></td>
      <td>string | null</td>
      <td><code>YYYY-MM-DDTHH:MM</code></td>
    </tr>
    <tr>
      <td><code>departure_terminal</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>arrival_terminal</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>seat_numbers</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>cabin_class</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>record_locator</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>manual_departure_date</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>manual_arrival_date</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>manual_departure_time</code></td>
      <td>string | null</td>
      <td><code>HH:MM</code></td>
    </tr>
    <tr>
      <td><code>manual_arrival_time</code></td>
      <td>string | null</td>
      <td><code>HH:MM</code></td>
    </tr>
    <tr>
      <td><code>manual_departure_from</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>manual_arrival_to</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>manual_airline</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>manual_duration</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>booked_by</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>confirmation_number</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>airline</code></td>
      <td>object | null</td>
      <td><code>{ id, active, fs_code, name }</code></td>
    </tr>
    <tr>
      <td><code>departure_airport</code></td>
      <td>object | null</td>
      <td><code>{ id, active, city, city_code, country_name, fs_code, name, utc_offset_hours }</code></td>
    </tr>
    <tr>
      <td><code>arrival_airport</code></td>
      <td>object | null</td>
      <td>The same fields as <code>departure_airport</code></td>
    </tr>
  </tbody>
</table>

### Contacts

Activity, accommodation and transportation events carry contacts on two tabs, as the builder
does: `contacts_mode` `list` uses `contacts`, `manual` uses `manual_contact`. Send only the
open tab: the other one filled is a `422`.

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
      <td><code>name</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>email</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>address</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>website</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>phone</code></td>
      <td>string | null</td>
      <td></td>
    </tr>
    <tr>
      <td><code>role</code></td>
      <td>string | null</td>
      <td>Items of <code>contacts</code> only; <code>manual_contact</code> has no <code>role</code></td>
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
      <td>Add, Change, Delete</td>
    </tr>
  </tbody>
</table>

Events reuse the [Files](files.md) scopes. A token holding `files:write` but not `files:read`
may add and change an event; the response then carries only its `id`.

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
      <td><code>/acc/{account_id}/proposals/{proposal_id}/events</code></td>
      <td><code>files:read</code></td>
      <td>List an itinerary's events</td>
    </tr>
    <tr>
      <td><code>GET</code></td>
      <td><code>/acc/{account_id}/proposals/{proposal_id}/events/{id}</code></td>
      <td><code>files:read</code></td>
      <td>Retrieve a single event</td>
    </tr>
    <tr>
      <td><code>POST</code></td>
      <td><code>/acc/{account_id}/proposals/{proposal_id}/events</code></td>
      <td><code>files:write</code></td>
      <td>Add an event</td>
    </tr>
    <tr>
      <td><code>PATCH</code></td>
      <td><code>/acc/{account_id}/proposals/{proposal_id}/events/{id}</code></td>
      <td><code>files:write</code></td>
      <td>Change an event</td>
    </tr>
    <tr>
      <td><code>DELETE</code></td>
      <td><code>/acc/{account_id}/proposals/{proposal_id}/events/{id}</code></td>
      <td><code>files:write</code></td>
      <td>Delete an event</td>
    </tr>
  </tbody>
</table>

## List an itinerary's events

```
GET /acc/{account_id}/proposals/{proposal_id}/events
```

Requires `files:read`. Lists the itinerary's events in date order. A lookbook has none, so its
list is empty. The list is paged: [pagination](README.md#pagination).

<table>
  <thead>
    <tr>
      <th>Query param</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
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
curl "https://connect.safariportal.dev/acc/{account_id}/proposals/{proposal_id}/events" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**: `data` is an array of [event objects](#the-event-object), with `meta`
as in [pagination](README.md#pagination).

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
      <td>The token lacks <code>files:read</code> or is bound to another account</td>
    </tr>
    <tr>
      <td><code>404</code></td>
      <td>An unknown or deleted proposal, one on a file you cannot see, or you are not an agent member of <code>{account_id}</code></td>
    </tr>
    <tr>
      <td><code>422</code></td>
      <td>A Classic Builder itinerary: <code>a Classic Builder itinerary's events are not available through the API</code></td>
    </tr>
  </tbody>
</table>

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
      <td>As for <a href="#list-an-itinerarys-events">List</a></td>
    </tr>
    <tr>
      <td><code>404</code></td>
      <td>As for List, or an event that is not on this proposal</td>
    </tr>
    <tr>
      <td><code>422</code></td>
      <td>A Classic Builder itinerary</td>
    </tr>
  </tbody>
</table>

## Add an event

```
POST /acc/{account_id}/proposals/{proposal_id}/events
```

Requires `files:write` and permission to edit the proposal. Adds one event, as the builder's
new-event form does. Send an `Idempotency-Key` header to make a retry safe, see
[Idempotent requests](README.md#idempotent-requests). The body is wrapped in an `event` object.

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
      <td><strong>Required.</strong> <code>flight</code>, <code>transportation</code>, <code>accommodation</code>, <code>activity</code>, <code>area</code> or <code>information</code></td>
    </tr>
    <tr>
      <td><code>start_date</code></td>
      <td>string</td>
      <td><strong>Required.</strong> <code>YYYY-MM-DD</code></td>
    </tr>
    <tr>
      <td><code>end_date</code></td>
      <td>string</td>
      <td><code>YYYY-MM-DD</code>, on or after <code>start_date</code>. Defaults to <code>start_date</code></td>
    </tr>
    <tr>
      <td><code>title</code></td>
      <td>string | null</td>
      <td>The event's title</td>
    </tr>
    <tr>
      <td><code>display_settings</code></td>
      <td>object</td>
      <td><code>{ &quot;mode&quot;: … }</code>, see <a href="#display-mode">Display mode</a>. Defaults to the kind's default mode</td>
    </tr>
    <tr>
      <td><code>data</code></td>
      <td>object</td>
      <td>The fields of the <code>kind</code>, see <a href="#event-data">Event data</a></td>
    </tr>
    <tr>
      <td><code>content_id</code></td>
      <td>string | null</td>
      <td>A Content Library page to put on the event, an id from <a href="contents.md#list-content-pages"><code>GET /contents</code></a>. Blank means no page</td>
    </tr>
  </tbody>
</table>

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
      <td><code>event</code> is missing, empty or not an object; the body is not valid JSON</td>
    </tr>
    <tr>
      <td><code>403</code></td>
      <td>The token lacks <code>files:write</code> or is bound to another account, or you may not edit this proposal</td>
    </tr>
    <tr>
      <td><code>404</code></td>
      <td>An unknown or deleted proposal, one on a file you cannot see, or you are not an agent member of <code>{account_id}</code></td>
    </tr>
    <tr>
      <td><code>409</code></td>
      <td>A request with the same <code>Idempotency-Key</code> is still running</td>
    </tr>
    <tr>
      <td><code>422</code></td>
      <td>A lookbook (<code>a lookbook takes no events</code>) or a Classic Builder itinerary; an unknown <code>kind</code>; a missing or malformed date, or <code>end_date</code> before <code>start_date</code>; a day-by-day event over 180 days; a <code>data</code> field of the wrong type or a bad time; a <code>content_id</code> that is not text, not a page in this account's Content Library, or does not fit the kind</td>
    </tr>
  </tbody>
</table>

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
- **`content_id`**: it cannot be changed here. Send back the one a `GET` shows (or blank when
  the event has none) and it is ignored; any other is a `422` with `source: content_id`.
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
      <td><code>event</code> is missing, empty or not an object; the body is not valid JSON</td>
    </tr>
    <tr>
      <td><code>403</code></td>
      <td>As for <a href="#add-an-event">Add</a>; checked before the <code>422</code>s</td>
    </tr>
    <tr>
      <td><code>404</code></td>
      <td>As for <a href="#add-an-event">Add</a>, or an event that is not on this proposal</td>
    </tr>
    <tr>
      <td><code>422</code></td>
      <td>A lookbook or a Classic Builder itinerary; a <code>content_id</code> other than the event's own (<code>source</code> names it); the validation errors of <a href="#add-an-event">Add</a>, applied to the event as changed</td>
    </tr>
  </tbody>
</table>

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
      <td>As for <a href="#add-an-event">Add</a></td>
    </tr>
    <tr>
      <td><code>404</code></td>
      <td>As for <a href="#change-an-event">Change</a></td>
    </tr>
    <tr>
      <td><code>422</code></td>
      <td>A lookbook or a Classic Builder itinerary</td>
    </tr>
  </tbody>
</table>

See [Errors](README.md#errors) and [Pagination](README.md#pagination) in the README for
shared conventions.
