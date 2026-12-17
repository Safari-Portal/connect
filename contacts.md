# Contacts

Contacts are the people and organizations in an account: **travelers**, **partners**,
and **suppliers**. The `type` field distinguishes them. Read endpoints return all
types; create and update currently support **travelers** only; delete supports any type.

All endpoints are nested under `/acc/{account_id}/`. The `{account_id}` must be an
account you are an agent member of; an account you are not a member of returns `404`, and a token bound to a different account returns `403`. If a
contact does not exist in that account, the endpoint returns `404`.

The token scope is not the only gate. Every endpoint here also requires the member the
token belongs to to hold the **Contacts** permission in that account — the same permission
that grants the Contacts area in the web UI. A member without it gets `403` on read and
write alike, whatever scopes the token carries, because a member who cannot browse the
contact list in the product must not be able to page it out through the API.

## The contact object

```json
{
  "id": "123",
  "first_name": "Jane",
  "last_name": "Doe",
  "middle_name": null,
  "preferred_name": "Janie",
  "title": "ms",
  "gender": "Female",
  "email": "jane@example.com",
  "alternative_email": null,
  "phone": "+1 555 0100",
  "alternative_phone": null,
  "company_name": null,
  "referred_by": { "id": "45", "display_name": "Jane Doe" },
  "type": "traveler",
  "tags": ["vip", "honeymoon"],
  "city": "Austin",
  "state_code": "TX",
  "country_code": "US",
  "country_name": "United States",
  "dob": "1985-06-15",
  "anniversary": "2010-08-20",
  "passport_expiration_date": "2035-12-31",
  "nationality": "American",
  "nationality_country_code": "US",
  "known_traveler_number": "123456789",
  "medical_issues": "Penicillin allergy",
  "dietary_preferences": "Vegetarian, no nuts",
  "drinks_preferences": "Sparkling water, no ice",
  "weight": "94 kg",
  "height": "188 cm",
  "emergency_contacts": [{ "name": "John Doe", "phone": "+1 555 0101" }],
  "custom_fields": [
    { "handle": "wedding_date", "name": "Wedding Date", "type": "date", "category": "general", "value": "2026-12-01" },
    { "handle": "travel_style", "name": "Travel Style", "type": "select", "category": "preferences", "value": ["Luxury"] },
    { "handle": "blood_type", "name": "Blood Type", "type": "text", "category": "health_dietary", "value": null }
  ],
  "created_at": "2026-06-24T10:00:00.000Z",
  "updated_at": "2026-06-24T10:00:00.000Z"
}
```

`type` is one of `traveler`, `partner`, `supplier`.

`city`, `state_code`, `country_code` and `country_name` are the coarse location of the
contact's **primary** address; each is `null` when unset. The street line and postal code are
encrypted at rest and are neither exposed nor filterable.

### The traveler profile

`dob`, `anniversary`, `medical_issues`, `dietary_preferences`, `drinks_preferences`, `weight`
and `height` are the traveler profile. All seven can be set on write: `dob` and `anniversary`
are `YYYY-MM-DD` or `null` (sent as `date_of_birth` and `anniversary_date`), and the rest are
free text or `null` (`weight` and `height` carry their unit, e.g. `"94 kg"`). All but `height`
are stored encrypted, and the same seven appear on each entry of a file's
[`travelers`](files.md) array.

`passport_expiration_date` (`YYYY-MM-DD` or `null`) is read-only: it is set from the dashboard
or a form mapped to it, not through this API. The passport number is not exposed.

`title`, `gender`, `nationality`, `nationality_country_code`, `known_traveler_number` and
`emergency_contacts` read back what the write fields of the same names set (emergency contacts
are written as `emergency_contacts_attributes`). `title` is one of `mr`, `mrs`, `ms`, `dr`,
`miss`, `mx`, `prof`, `sir`, `lady`, `dame`, `lord`, `prefer_not_to_say`. `nationality` is the
label for `nationality_country_code` when the contact has one, and the free text as recorded
otherwise. `emergency_contacts` is `[]` when none is set.

### Custom fields

`custom_fields` lists every custom field the account added to its Traveler contacts, in the
order the contact profile shows them, with this contact's value. A field with no value is still
listed: `value` is `null`, or `[]` for a multi-select field. Partners and suppliers have no
`custom_fields` key at all, because custom fields apply to travelers only.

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
      <td><code>handle</code></td>
      <td>string</td>
      <td>The custom field handle, e.g. <code>wedding_date</code>. Stable when the field is renamed</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>string</td>
      <td>The field name shown on the profile</td>
    </tr>
    <tr>
      <td><code>type</code></td>
      <td>string</td>
      <td><code>text</code>, <code>date</code> or <code>select</code></td>
    </tr>
    <tr>
      <td><code>category</code></td>
      <td>string</td>
      <td><code>personal_information</code>, <code>general</code>, <code>health_dietary</code> or <code>preferences</code></td>
    </tr>
    <tr>
      <td><code>value</code></td>
      <td>string, array or null</td>
      <td>Text or option as a string, a date as <code>YYYY-MM-DD</code>, a multi-select as a list</td>
    </tr>
  </tbody>
</table>

To list the fields with their options (for example, before writing a value), use
[Contact Custom Fields](contact_custom_fields.md). The same `custom_fields` array appears on
each entry of a file's [`travelers`](files.md) array.

### What the write endpoints return

Create and update answer to `contacts:write`, and echoing a record back is a **read**. A token
holding `contacts:write` without `contacts:read` therefore receives only the contact's id:

```json
{ "data": { "id": "123" } }
```

The id is always returned, so a write-only client can still reference what it created. Add
`contacts:read` to the grant to get the full contact back instead. The same rule applies to
[files](files.md).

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
      <td><code>contacts:read</code></td>
      <td>List, Get</td>
    </tr>
    <tr>
      <td><code>contacts:write</code></td>
      <td>Create, Update</td>
    </tr>
    <tr>
      <td><code>contacts:delete</code></td>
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
      <td><code>/acc/{account_id}/contacts</code></td>
      <td><code>contacts:read</code></td>
      <td>List / filter contacts</td>
    </tr>
    <tr>
      <td><code>GET</code></td>
      <td><code>/acc/{account_id}/contacts/{id}</code></td>
      <td><code>contacts:read</code></td>
      <td>Retrieve a contact</td>
    </tr>
    <tr>
      <td><code>POST</code></td>
      <td><code>/acc/{account_id}/contacts</code></td>
      <td><code>contacts:write</code></td>
      <td>Create a traveler</td>
    </tr>
    <tr>
      <td><code>PATCH</code></td>
      <td><code>/acc/{account_id}/contacts/{id}</code></td>
      <td><code>contacts:write</code></td>
      <td>Update a traveler</td>
    </tr>
    <tr>
      <td><code>DELETE</code></td>
      <td><code>/acc/{account_id}/contacts/{id}</code></td>
      <td><code>contacts:delete</code></td>
      <td>Delete a contact</td>
    </tr>
  </tbody>
</table>

A contact's form submissions are listed by the [Form Submissions](form_submissions.md)
endpoint, which answers to `forms:read` rather than `contacts:read`.

## List contacts

```
GET /acc/{account_id}/contacts
```

Requires `contacts:read`. Returns all contact types for the account, paginated.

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
    <tr>
      <td><code>scope</code></td>
      <td>Filter by type: <code>travelers</code>, <code>partners</code>, or <code>suppliers</code></td>
    </tr>
    <tr>
      <td><code>order</code></td>
      <td>Sort order. One of <code>created-desc</code> (default), <code>created-asc</code>, <code>name-asc</code>, <code>name-desc</code>, <code>recent_trip-asc</code>, <code>recent_trip-desc</code>, <code>contact_person-asc</code>, <code>contact_person-desc</code> (the last two apply to <code>scope=suppliers</code> only)</td>
    </tr>
    <tr>
      <td><code>q</code></td>
      <td>Full-text search</td>
    </tr>
    <tr>
      <td><code>tags[]</code></td>
      <td>Filter by tag</td>
    </tr>
    <tr>
      <td><code>owner_ids[]</code></td>
      <td>Filter by owning member id (any of a contact's owners). <code>none</code> matches contacts with no owner; combined with ids it returns the union</td>
    </tr>
    <tr>
      <td><code>country_codes[]</code></td>
      <td>Filter by primary-address country (ISO 3166-1 alpha-2, e.g. <code>US</code>)</td>
    </tr>
    <tr>
      <td><code>cities[]</code></td>
      <td>Filter by primary-address city (case-insensitive, exact match)</td>
    </tr>
    <tr>
      <td><code>birthday_window</code></td>
      <td>Contacts whose birthday falls in <code>next_7_days</code>, <code>this_week</code>, or <code>next_week</code> (travelers only; a non-traveler <code>scope</code> is a 400)</td>
    </tr>
    <tr>
      <td><code>anniversary_window</code></td>
      <td>Contacts whose anniversary falls in the same windows (travelers only)</td>
    </tr>
  </tbody>
</table>

When no filters are given, all types are returned, ordered by name. Providing
`scope`/`q`/filters narrows the results and switches the default order to `created-desc`;
`order` on its own is not a filter, so it does not make that switch and an otherwise
unfiltered list stays ordered by name.

An unrecognized `scope` is dropped rather than rejected, and what you get back then depends
on whether anything else narrowed the request: on its own it falls back to **all types**, but
alongside any other filter it falls back to **travelers** — so `?scope=bogus&q=smith` silently
excludes partners and suppliers. Spell `scope` correctly rather than relying on either.

`birthday_window`/`anniversary_window` are the opposite: an unrecognized window, or a window
combined with a non-traveler `scope`, is a `400` — silently dropping either would return an
unfiltered page that reads as an answer.

```bash
curl "https://connect.safariportal.dev/acc/{account_id}/contacts?scope=partners&limit=50" \
  -H "Authorization: Bearer <access_token>"
```

`country_codes[]` and `cities[]` read the same primary address the contact displays, so a
contact is never returned for a country it does not show.

Repeat both filters rather than comma-separating them — `country_codes[]=US&country_codes[]=KE`,
not `country_codes=US,KE`. A comma-separated value is not a shape this API reads, so it is
ignored like any other unrecognized parameter and you get an unfiltered list back. An
unrecognized country *code* is different: `country_codes[]=Kenya` returns a `400`, because the
parameter was understood and its value was not.

```bash
curl "https://connect.safariportal.dev/acc/{account_id}/contacts?country_codes[]=US&country_codes[]=KE" \
  -H "Authorization: Bearer <access_token>"
```

## Retrieve a contact

```
GET /acc/{account_id}/contacts/{id}
```

Requires `contacts:read`. Returns `404` if the contact does not exist in the account.

```bash
curl https://connect.safariportal.dev/acc/{account_id}/contacts/123 \
  -H "Authorization: Bearer <access_token>"
```

## Create a contact (traveler)

```
POST /acc/{account_id}/contacts
```

Send an `Idempotency-Key` header to make a retry safe — see [Idempotent requests](README.md#idempotent-requests).

Requires `contacts:write`. Creates a traveler. `first_name` and `last_name` are
required. Returns `201` with the created contact, or `422` with validation details.

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th width="100%">Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>first_name</code> <em>(required)</em></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>last_name</code> <em>(required)</em></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>middle_name</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>preferred_name</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>title</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>email</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>alternative_email</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>phone</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>alternative_phone</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>date_of_birth</code></td>
      <td>date</td>
    </tr>
    <tr>
      <td><code>anniversary_date</code></td>
      <td>date</td>
    </tr>
    <tr>
      <td><code>known_traveler_number</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>gender</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>nationality</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>nationality_country_code</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>medical_issues</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>dietary_preferences</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>drinks_preferences</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>weight</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>height</code></td>
      <td>string</td>
    </tr>
    <tr>
      <td><code>referred_by_id</code></td>
      <td>string (contact id)</td>
    </tr>
    <tr>
      <td><code>tags</code></td>
      <td>array of strings</td>
    </tr>
    <tr>
      <td><code>emergency_contacts_attributes</code></td>
      <td>array of <code>{ name, phone }</code></td>
    </tr>
    <tr>
      <td><code>custom_fields</code></td>
      <td>array of <code>{ handle, value }</code></td>
    </tr>
  </tbody>
</table>

`nationality_country_code` is an ISO 3166-1 alpha-2 code (e.g. `BR`) and takes precedence
over the free-text `nationality` when both are sent.

`custom_fields` sets custom field values. Each entry names a field by its
[handle](contact_custom_fields.md) and gives its value:

- **text**: a string.
- **date**: a `YYYY-MM-DD` string.
- **select**: one of the field's `options`, as a string. A multi-select field takes a list of
  options instead.
- `null`, `""` or `[]` clears the value.

Fields you leave out keep their value, and an empty `custom_fields` list changes nothing. A handle
listed twice in the same request is a `422`. Changing only custom fields does not change the
contact's `updated_at`. If any
entry is invalid (unknown handle, no `value` key, a value that is not a string, a date in another
format, an option the field does not have, a list on a single-value field), the request returns `422` naming the field, and nothing
is saved. Writing custom fields needs an account plan that
includes custom profile fields; without it the request returns `403`. Reading them does not.

```bash
curl -X POST https://connect.safariportal.dev/acc/{account_id}/contacts \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "contact": {
      "first_name": "Jane",
      "last_name": "Doe",
      "email": "jane@example.com",
      "tags": ["vip", "honeymoon"]
    }
  }'
```

## Update a contact (traveler)

```
PATCH /acc/{account_id}/contacts/{id}
```

Requires `contacts:write`. Accepts the same fields as create. Returns `200` with the
updated contact, `404` if it does not exist in the account, or `422` on validation
failure.

```bash
curl -X PATCH https://connect.safariportal.dev/acc/{account_id}/contacts/123 \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{ "contact": { "preferred_name": "Janie" } }'
```

Set one custom field and clear another:

```bash
curl -X PATCH https://connect.safariportal.dev/acc/{account_id}/contacts/123 \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "contact": {
      "custom_fields": [
        { "handle": "wedding_date", "value": "2026-12-01" },
        { "handle": "blood_type", "value": null }
      ]
    }
  }'
```

## Delete a contact

```
DELETE /acc/{account_id}/contacts/{id}
```

Requires `contacts:delete`. Deletes any contact type: partners and suppliers need the member's
permission to manage them, and a member restricted to their own contacts can delete only those
(otherwise `403`). The delete is **permanent**. Returns `204` with no
body, `404` if the contact does not exist in the account, or `409` if the contact is the sole
recipient of an invoice with payments.

```bash
curl -X DELETE https://connect.safariportal.dev/acc/{account_id}/contacts/123 \
  -H "Authorization: Bearer <access_token>"
```
