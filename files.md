# Files

"Files" are trips / tour requests in Safari Portal — the central planning record for
a traveler's trip. Every file moves through a `status` lifecycle: **leads → pipeline →
confirmed → completed → archived**. (Note: the list endpoint's `scope` filter uses a
broader vocabulary — `planning`, `traveling`, `deleted` — described under
[List files](#list-files).)

All endpoints are nested under `/acc/{account_id}/`. The `{account_id}` must be an
account you are an agent member of; an account you are not a member of returns `404`, and a token bound to a different account returns `403`. If a
file does not exist in that account, or is not visible to the member, the endpoint
returns `404`. Visibility is governed by the member's dashboard permissions: consultants
see only their own files; owners and managers see all files in the account.

## The file object

```json
{
  "id": "42",
  "name": "Smith Safari 2027",
  "status": "pipeline",
  "priority": "high",
  "stage_id": "7",
  "source": { "id": "3", "name": "Referral" },
  "trip_type": { "id": "1", "name": "Honeymooner" },
  "travel_region": { "id": "5", "name": "East Africa" },
  "license_type": "standard",
  "channel": "B2C - Direct Client",
  "consultant_id": "11",
  "sales_consultants": [{ "id": "11", "name": "Rachel West" }],
  "partner_agents": [{ "id": "77", "name": "Sarah Johansson (Moody Inc)" }],
  "trip_leaders": [],
  "suppliers": [{ "id": "79", "name": "Old Buddy (Bulls and Co)" }],
  "tags": ["honeymoon", "africa"],
  "travelers": [
    {
      "id": "101",
      "first_name": "Ada",
      "last_name": "Smith",
      "middle_name": null,
      "preferred_name": null,
      "email": "ada.smith@example.com",
      "alternative_email": null,
      "phone": "+1-555-0100",
      "alternative_phone": null,
      "company_name": null,
      "type": "traveler",
      "tags": [],
      "city": "Austin",
      "state_code": "TX",
      "country_code": "US",
      "country_name": "United States",
      "dob": "1985-06-15",
      "anniversary": "2010-08-20",
      "passport_expiration_date": "2035-12-31",
      "medical_issues": "Penicillin allergy",
      "dietary_preferences": "Vegetarian, no nuts",
      "drinks_preferences": "Sparkling water, no ice",
      "weight": "94 kg",
      "height": "188 cm",
      "created_at": "2026-01-10T09:00:00.000Z",
      "updated_at": "2026-05-02T11:15:00.000Z"
    }
  ],
  "start_date": "2027-03-10",
  "end_date": "2027-03-24",
  "estimated_start_date": "2027-03-08",
  "estimated_end_date": "2027-03-22",
  "created_at": "2026-06-01T08:00:00.000Z",
  "confirmed_at": "2026-08-14T16:45:00.000Z",
  "updated_at": "2026-06-15T12:30:00.000Z"
}
```

### File object fields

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
      <td>Unique identifier for the file</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>string</td>
      <td>Display name of the file (<code>file_name</code> in the app)</td>
    </tr>
    <tr>
      <td><code>status</code></td>
      <td>string</td>
      <td>Lifecycle status: one of <code>leads</code>, <code>pipeline</code>, <code>confirmed</code>, <code>completed</code>, <code>archived</code></td>
    </tr>
    <tr>
      <td><code>priority</code></td>
      <td>string</td>
      <td>Priority level: one of <code>na</code>, <code>low</code>, <code>medium</code>, <code>high</code>, <code>top</code></td>
    </tr>
    <tr>
      <td><code>stage_id</code></td>
      <td>string | null</td>
      <td>ID of the pipeline stage the file is in — resolve via the <a href="file_stages.md">File Stages</a> endpoint</td>
    </tr>
    <tr>
      <td><code>source</code></td>
      <td>object | null</td>
      <td><code>{id, name}</code> reference to the lead source, or <code>null</code> — see <a href="file_sources.md">File Sources</a></td>
    </tr>
    <tr>
      <td><code>trip_type</code></td>
      <td>object | null</td>
      <td><code>{id, name}</code> reference to the trip type, or <code>null</code> — see <a href="file_trip_types.md">File Trip Types</a></td>
    </tr>
    <tr>
      <td><code>travel_region</code></td>
      <td>object | null</td>
      <td><code>{id, name}</code> reference to the travel region, or <code>null</code> — see <a href="file_travel_regions.md">File Travel Regions</a></td>
    </tr>
    <tr>
      <td><code>license_type</code></td>
      <td>string | null</td>
      <td>License type associated with the file</td>
    </tr>
    <tr>
      <td><code>channel</code></td>
      <td>string | null</td>
      <td>Acquisition channel for the file — one of the values listed by <a href="file_channels.md">File Channels</a></td>
    </tr>
    <tr>
      <td><code>consultant_id</code></td>
      <td>string | null</td>
      <td>ID of the primary consultant — the file owner (a <strong>user</strong> id) — resolve via the <a href="users.md">Users</a> endpoint</td>
    </tr>
    <tr>
      <td><code>sales_consultants</code></td>
      <td>array of objects</td>
      <td><code>{id, name}</code> references to the team members (<strong>user</strong> ids) assigned as sales consultants — resolve via the <a href="users.md">Users</a> endpoint. <code>[]</code> when none are assigned. Returned by show, create and update; the list endpoint never includes it.</td>
    </tr>
    <tr>
      <td><code>partner_agents</code></td>
      <td>array of objects</td>
      <td><code>{id, name}</code> references to the partner agent <strong>contacts</strong> on the file — resolve via the <a href="contacts.md">Contacts</a> endpoint. Names carry the company in parentheses when the contact has one. Returned by show, create and update; the list endpoint never includes it.</td>
    </tr>
    <tr>
      <td><code>trip_leaders</code></td>
      <td>array of objects</td>
      <td><code>{id, name}</code> references to the trip leader <strong>contacts</strong> on the file — resolve via the <a href="contacts.md">Contacts</a> endpoint. Names carry the company in parentheses when the contact has one. Returned by show, create and update; the list endpoint never includes it.</td>
    </tr>
    <tr>
      <td><code>suppliers</code></td>
      <td>array of objects</td>
      <td><code>{id, name}</code> references to the supplier <strong>contacts</strong> on the file — resolve via the <a href="contacts.md">Contacts</a> endpoint. Names carry the company in parentheses when the contact has one. Returned by show, create and update; the list endpoint never includes it.</td>
    </tr>
    <tr>
      <td><code>tags</code></td>
      <td>array of strings</td>
      <td>Tags applied to the file</td>
    </tr>
    <tr>
      <td><code>travelers</code></td>
      <td>array of <a href="contacts.md">Contact</a> objects</td>
      <td>The traveler contacts linked to the file, expanded in full. <strong>Only present when your token holds <code>contacts:read</code></strong> — it carries contact data, not file data, so a <code>files:read</code>-only token receives no <code>travelers</code> key at all (distinct from <code>[]</code>, which means the file genuinely has no travelers). Returned by show, create and update; the list endpoint never includes it.</td>
    </tr>
    <tr>
      <td><code>start_date</code></td>
      <td>string (date) | null</td>
      <td>Trip start date (<code>YYYY-MM-DD</code>), taken from the confirmed itinerary; <code>null</code> until the file is confirmed with dates. This is the value the <code>start_date-asc</code> / <code>start_date-desc</code> search order sorts on.</td>
    </tr>
    <tr>
      <td><code>end_date</code></td>
      <td>string (date) | null</td>
      <td>Trip end date (<code>YYYY-MM-DD</code>), taken from the confirmed itinerary; <code>null</code> until the file is confirmed with dates</td>
    </tr>
    <tr>
      <td><code>estimated_start_date</code></td>
      <td>string (date) | null</td>
      <td>Planned trip start (<code>YYYY-MM-DD</code>) the team entered while the file was a lead or in planning; <code>null</code> when not set. Kept, and still editable, after confirmation, so read <code>start_date</code> for the confirmed trip. This is the value the <code>estimated_start_date-asc</code> / <code>estimated_start_date-desc</code> search order sorts on.</td>
    </tr>
    <tr>
      <td><code>estimated_end_date</code></td>
      <td>string (date) | null</td>
      <td>Planned trip end (<code>YYYY-MM-DD</code>); <code>null</code> when not set. Always set together with <code>estimated_start_date</code>, on or after it.</td>
    </tr>
    <tr>
      <td><code>created_at</code></td>
      <td>string (ISO 8601)</td>
      <td>When the file was created</td>
    </tr>
    <tr>
      <td><code>confirmed_at</code></td>
      <td>string (ISO 8601) | null</td>
      <td>When the file was confirmed; <code>null</code> while it is still a lead or in the pipeline. Together with <code>created_at</code> this brackets the file's time to confirm.</td>
    </tr>
    <tr>
      <td><code>updated_at</code></td>
      <td>string (ISO 8601)</td>
      <td>When the file was last updated</td>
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
      <td>List, Get</td>
    </tr>
    <tr>
      <td><code>files:write</code></td>
      <td>Create, Update</td>
    </tr>
    <tr>
      <td><code>files:delete</code></td>
      <td>Delete</td>
    </tr>
  </tbody>
</table>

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
      <td><code>/acc/{account_id}/files</code></td>
      <td><code>files:read</code></td>
      <td>List / filter files</td>
    </tr>
    <tr>
      <td><code>GET</code></td>
      <td><code>/acc/{account_id}/files/{id}</code></td>
      <td><code>files:read</code></td>
      <td>Retrieve a file</td>
    </tr>
    <tr>
      <td><code>POST</code></td>
      <td><code>/acc/{account_id}/files</code></td>
      <td><code>files:write</code></td>
      <td>Create a file</td>
    </tr>
    <tr>
      <td><code>PATCH</code></td>
      <td><code>/acc/{account_id}/files/{id}</code></td>
      <td><code>files:write</code></td>
      <td>Update a file</td>
    </tr>
    <tr>
      <td><code>DELETE</code></td>
      <td><code>/acc/{account_id}/files/{id}</code></td>
      <td><code>files:delete</code></td>
      <td>Delete a file</td>
    </tr>
  </tbody>
</table>

## List files

```
GET /acc/{account_id}/files
```

Requires `files:read`. With no filter parameters, returns all files visible to the
member, ordered by name. The list response carries no traveler information at all —
`travelers` is returned only by [Retrieve a file](#retrieve-a-file), create and update. Supplying any of the filters below narrows the results;
`scope` alone is enough to filter by lifecycle stage. Supports
[pagination](README.md#pagination) via `page` and `limit`.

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
      <td><code>page</code></td>
      <td>integer</td>
      <td>Page number (default <code>1</code>)</td>
    </tr>
    <tr>
      <td><code>limit</code></td>
      <td>integer</td>
      <td>Items per page (default <code>25</code>, maximum <code>100</code>)</td>
    </tr>
    <tr>
      <td><code>scope</code></td>
      <td>string</td>
      <td>Lifecycle stage to filter within. One of <code>leads</code>, <code>planning</code>, <code>confirmed</code>, <code>traveling</code>, <code>completed</code>, <code>archived</code>, <code>deleted</code>. When any filter other than <code>scope</code> is supplied without a <code>scope</code>, it defaults to <code>planning</code>.</td>
    </tr>
    <tr>
      <td><code>q</code></td>
      <td>string</td>
      <td>Full-text search across file name, linked itineraries, lookbooks, portals, and dashboards</td>
    </tr>
    <tr>
      <td><code>order</code></td>
      <td>string</td>
      <td>Sort order. One of <code>created-desc</code> (default), <code>created-asc</code>, <code>file_name-asc</code>, <code>file_name-desc</code>, <code>priority-asc</code>, <code>priority-desc</code>, <code>start_date-asc</code>, <code>start_date-desc</code>, <code>estimated_start_date-asc</code>, <code>estimated_start_date-desc</code></td>
    </tr>
    <tr>
      <td><code>stage_id</code></td>
      <td>string</td>
      <td>Filter by pipeline stage ID</td>
    </tr>
    <tr>
      <td><code>consultant_ids[]</code></td>
      <td>array of strings</td>
      <td>Filter by primary consultant</td>
    </tr>
    <tr>
      <td><code>sales_consultant_ids[]</code></td>
      <td>array of strings</td>
      <td>Filter by sales consultant (member)</td>
    </tr>
    <tr>
      <td><code>partner_agent_ids[]</code></td>
      <td>array of strings</td>
      <td>Filter by partner agent (contact)</td>
    </tr>
    <tr>
      <td><code>supplier_ids[]</code></td>
      <td>array of strings</td>
      <td>Filter by supplier (contact)</td>
    </tr>
    <tr>
      <td><code>trip_leader_ids[]</code></td>
      <td>array of strings</td>
      <td>Filter by trip leader (contact)</td>
    </tr>
    <tr>
      <td><code>priorities[]</code></td>
      <td>array of strings</td>
      <td>Filter by priority token (<code>na</code>, <code>low</code>, <code>medium</code>, <code>high</code>, <code>top</code>)</td>
    </tr>
    <tr>
      <td><code>tags[]</code></td>
      <td>array of strings</td>
      <td>Filter by tag (files must have all supplied tags)</td>
    </tr>
    <tr>
      <td><code>source_category_ids[]</code></td>
      <td>array of strings</td>
      <td>Filter by lead source ID — see <a href="file_sources.md">File Sources</a></td>
    </tr>
    <tr>
      <td><code>trip_type_category_ids[]</code></td>
      <td>array of strings</td>
      <td>Filter by trip type ID — see <a href="file_trip_types.md">File Trip Types</a></td>
    </tr>
    <tr>
      <td><code>travel_region_category_ids[]</code></td>
      <td>array of strings</td>
      <td>Filter by travel region ID — see <a href="file_travel_regions.md">File Travel Regions</a></td>
    </tr>
  </tbody>
</table>

```bash
curl "https://connect.safariportal.dev/acc/{account_id}/files?scope=leads&q=safari&tags[]=honeymoon" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": [
    {
      "id": "42",
      "name": "Smith Safari 2027",
      "status": "pipeline",
      "priority": "high",
      "stage_id": "7",
      "source": { "id": "3", "name": "Referral" },
      "trip_type": { "id": "1", "name": "Honeymooner" },
      "travel_region": { "id": "5", "name": "East Africa" },
      "license_type": "standard",
      "channel": "B2C - Direct Client",
      "consultant_id": "11",
      "tags": ["honeymoon", "africa"],
      "start_date": "2027-03-10",
      "end_date": "2027-03-24",
      "estimated_start_date": "2027-03-08",
      "estimated_end_date": "2027-03-22",
      "created_at": "2026-06-01T08:00:00.000Z",
      "confirmed_at": "2026-08-14T16:45:00.000Z",
      "updated_at": "2026-06-15T12:30:00.000Z"
    }
  ],
  "meta": {
    "total_count": 84,
    "total_pages": 9,
    "current_page": 1,
    "current_count": 10,
    "next_page": 2,
    "prev_page": null,
    "first_page": true,
    "last_page": false,
    "out_of_range": false
  }
}
```

## Retrieve a file

```
GET /acc/{account_id}/files/{id}
```

Requires `files:read`. Returns `404` if the file does not exist, belongs to another
account, or is not visible to the member.

```bash
curl https://connect.safariportal.dev/acc/{account_id}/files/42 \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": {
    "id": "42",
    "name": "Smith Safari 2027",
    "status": "pipeline",
    "priority": "high",
    "stage_id": "7",
    "source": { "id": "3", "name": "Referral" },
    "trip_type": { "id": "1", "name": "Honeymooner" },
    "travel_region": { "id": "5", "name": "East Africa" },
    "license_type": "standard",
    "channel": "B2C - Direct Client",
    "consultant_id": "11",
    "tags": ["honeymoon", "africa"],
    "travelers": [
      {
        "id": "101",
        "first_name": "Ada",
        "last_name": "Smith",
        "middle_name": null,
        "preferred_name": null,
        "email": "ada.smith@example.com",
        "alternative_email": null,
        "phone": "+1-555-0100",
        "alternative_phone": null,
        "company_name": null,
        "type": "traveler",
        "tags": [],
        "city": "Austin",
        "state_code": "TX",
        "country_code": "US",
        "country_name": "United States",
        "dob": "1985-06-15",
        "anniversary": "2010-08-20",
        "passport_expiration_date": "2035-12-31",
        "medical_issues": "Penicillin allergy",
        "dietary_preferences": "Vegetarian, no nuts",
        "drinks_preferences": "Sparkling water, no ice",
        "weight": "94 kg",
        "height": "188 cm",
        "created_at": "2026-01-10T09:00:00.000Z",
        "updated_at": "2026-05-02T11:15:00.000Z"
      }
    ],
    "start_date": "2027-03-10",
    "end_date": "2027-03-24",
    "estimated_start_date": "2027-03-08",
    "estimated_end_date": "2027-03-22",
    "created_at": "2026-06-01T08:00:00.000Z",
    "confirmed_at": "2026-08-14T16:45:00.000Z",
    "updated_at": "2026-06-15T12:30:00.000Z"
  }
}
```

## Create a file

```
POST /acc/{account_id}/files
```

Send an `Idempotency-Key` header to make a retry safe — see [Idempotent requests](README.md#idempotent-requests).

Requires `files:write`. New files are always created in **leads** status. Returns `201`
with the created file on success. Returns `422` with validation details on failure.
Returns `400` if the request body does not contain a `file` key.

The request body must wrap fields in a `file` object:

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
      <td><code>file_name</code></td>
      <td>string</td>
      <td>Name / title of the file</td>
    </tr>
    <tr>
      <td><code>priority</code></td>
      <td>string</td>
      <td>Priority token: one of <code>na</code>, <code>low</code>, <code>medium</code>, <code>high</code>, <code>top</code></td>
    </tr>
    <tr>
      <td><code>stage_id</code></td>
      <td>string</td>
      <td>Pipeline stage ID</td>
    </tr>
    <tr>
      <td><code>source_category_id</code></td>
      <td>string</td>
      <td>Lead source ID — look up via <a href="file_sources.md">File Sources</a></td>
    </tr>
    <tr>
      <td><code>trip_type_category_id</code></td>
      <td>string</td>
      <td>Trip type ID — look up via <a href="file_trip_types.md">File Trip Types</a></td>
    </tr>
    <tr>
      <td><code>travel_region_category_id</code></td>
      <td>string</td>
      <td>Travel region ID — look up via <a href="file_travel_regions.md">File Travel Regions</a></td>
    </tr>
    <tr>
      <td><code>license_type</code></td>
      <td>string</td>
      <td>License type</td>
    </tr>
    <tr>
      <td><code>channel</code></td>
      <td>string</td>
      <td>Acquisition channel — one of the values listed by <a href="file_channels.md">File Channels</a> (otherwise <code>422</code>); <code>null</code> clears it</td>
    </tr>
    <tr>
      <td><code>tags</code></td>
      <td>array of strings</td>
      <td>Tags to apply to the file</td>
    </tr>
    <tr>
      <td><code>consultant_id</code></td>
      <td>string</td>
      <td>The file owner (a <strong>user</strong> id — look up via <a href="users.md">Users</a>). Must be an active team member of the account, otherwise <code>422</code>; <code>null</code> is rejected. Defaults to the caller on create. Changing it on update hands the file over exactly like <strong>Change File Owner</strong> in the app: the guest portal and chat channels move to the new owner and the activity log records it.</td>
    </tr>
    <tr>
      <td><code>sales_consultant_ids[]</code></td>
      <td>array of strings</td>
      <td>User IDs of active team members of the account, otherwise <code>422</code>. On update, those already on the file are also accepted. Echoed back in the <code>sales_consultants</code> response field.</td>
    </tr>
    <tr>
      <td><code>partner_agent_ids[]</code></td>
      <td>array of strings</td>
      <td>Partner contacts of the account, otherwise <code>422</code>. On update, those already on the file are also accepted. Echoed back in the <code>partner_agents</code> response field.</td>
    </tr>
    <tr>
      <td><code>trip_leader_ids[]</code></td>
      <td>array of strings</td>
      <td>Contacts of the account, otherwise <code>422</code>. On update, those already on the file are also accepted. Echoed back in the <code>trip_leaders</code> response field.</td>
    </tr>
    <tr>
      <td><code>supplier_ids[]</code></td>
      <td>array of strings</td>
      <td>Contacts of the account, otherwise <code>422</code>. On update, those already on the file are also accepted. Echoed back in the <code>suppliers</code> response field.</td>
    </tr>
    <tr>
      <td><code>traveler_ids[]</code></td>
      <td>array of strings</td>
      <td>Traveler contacts to link. Must belong to your account (otherwise <code>422</code>).</td>
    </tr>
    <tr>
      <td><code>estimated_start_date</code></td>
      <td>string (date) | null</td>
      <td>Planned trip start (<code>YYYY-MM-DD</code>, otherwise <code>422</code>). The file must end up with both estimated dates or neither (otherwise <code>422</code>). On update an omitted date keeps its stored value, so clear them by sending both as <code>null</code>.</td>
    </tr>
    <tr>
      <td><code>estimated_end_date</code></td>
      <td>string (date) | null</td>
      <td>Planned trip end (<code>YYYY-MM-DD</code>, otherwise <code>422</code>), on or after <code>estimated_start_date</code> (otherwise <code>422</code>). Same both-or-neither rule.</td>
    </tr>
  </tbody>
</table>

> **`traveler_ids` uses replace semantics.** The supplied array becomes the file's
> complete traveler set: contacts not listed are unlinked, new ones are added. Send `[]`
> to remove all travelers. Omit the key entirely to leave the existing travelers unchanged.

```bash
curl -X POST https://connect.safariportal.dev/acc/{account_id}/files \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "file": {
      "file_name": "Smith Safari 2027",
      "priority": "high",
      "tags": ["honeymoon", "africa"],
      "estimated_start_date": "2027-03-08",
      "estimated_end_date": "2027-03-22",
      "traveler_ids": ["101", "102"]
    }
  }'
```

**Response `201`**

```json
{
  "data": {
    "id": "42",
    "name": "Smith Safari 2027",
    "status": "leads",
    "priority": "high",
    "stage_id": null,
    "source": null,
    "trip_type": null,
    "travel_region": null,
    "license_type": null,
    "channel": null,
    "consultant_id": null,
    "tags": ["honeymoon", "africa"],
    "travelers": [
      {
        "id": "101",
        "first_name": "Ada",
        "last_name": "Smith",
        "middle_name": null,
        "preferred_name": null,
        "email": "ada.smith@example.com",
        "alternative_email": null,
        "phone": "+1-555-0100",
        "alternative_phone": null,
        "company_name": null,
        "type": "traveler",
        "tags": [],
        "city": "Austin",
        "state_code": "TX",
        "country_code": "US",
        "country_name": "United States",
        "dob": "1985-06-15",
        "anniversary": "2010-08-20",
        "passport_expiration_date": "2035-12-31",
        "medical_issues": "Penicillin allergy",
        "dietary_preferences": "Vegetarian, no nuts",
        "drinks_preferences": "Sparkling water, no ice",
        "weight": "94 kg",
        "height": "188 cm",
        "created_at": "2026-01-10T09:00:00.000Z",
        "updated_at": "2026-05-02T11:15:00.000Z"
      }
    ],
    "start_date": null,
    "end_date": null,
    "estimated_start_date": "2027-03-08",
    "estimated_end_date": "2027-03-22",
    "created_at": "2026-06-25T09:00:00.000Z",
    "confirmed_at": null,
    "updated_at": "2026-06-25T09:00:00.000Z"
  }
}
```

### What the write endpoints return

Create and update answer to `files:write`, and echoing a record back is a **read**. A token
holding `files:write` without `files:read` receives only the file's id:

```json
{ "data": { "id": "42" } }
```

The id is always returned, so a write-only client can still reference what it created. Add
`files:read` for the full file, and `contacts:read` on top for the `travelers` array.

## Update a file

```
PATCH /acc/{account_id}/files/{id}
```

Requires `files:write`. Accepts the same fields as [Create a file](#create-a-file).
Returns `200` with the updated file, `404` if the file does not exist in the account or
is not visible to the member, or `422` on validation failure.

```bash
curl -X PATCH https://connect.safariportal.dev/acc/{account_id}/files/42 \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{ "file": { "priority": "medium", "tags": ["honeymoon", "africa", "luxury"] } }'
```

## Delete a file

```
DELETE /acc/{account_id}/files/{id}
```

Requires `files:delete`. Deletes the file with its itineraries, lookbooks, guest portals and
proposals. The delete is soft: the file can be restored in Safari Portal from **Recently
Deleted** during the retention period. Returns `204` with no body, `404` if the file does not
exist in the account, is not visible to the member, or is already deleted, or `409` if the file
has pending or paid payments.

```bash
curl -X DELETE https://connect.safariportal.dev/acc/{account_id}/files/42 \
  -H "Authorization: Bearer <access_token>"
```

See [Errors](README.md#errors) and [Pagination](README.md#pagination) in the README for
shared conventions.
