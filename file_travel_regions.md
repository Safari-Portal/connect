# File Travel Regions

Travel regions are the account-defined destination values used on files (trips / tour
requests) — e.g. "East Africa", "Southern Africa". Use this endpoint to enumerate the
account's configured travel regions — for building pickers and filters — and to look
up the id to send as `travel_region_category_id` when creating or updating a
[file](files.md). The file's own `travel_region` field already embeds the resolved
`{id, name}`, so no lookup is needed just to read it back.

This is a **read-only** API: travel regions can only be listed.

All endpoints are nested under `/acc/{account_id}/`. The `{account_id}` must be an
account you are an agent member of; an account you are not a member of returns `404`,
and a token bound to a different account returns `403`.

## The travel region object

```json
{
  "id": "5",
  "name": "East Africa"
}
```

### Travel region object fields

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
      <td>Unique identifier — matches the <code>id</code> in a file's <code>travel_region</code> object, and the <code>travel_region_category_id</code> write param</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>string</td>
      <td>Display name (e.g. &quot;East Africa&quot;)</td>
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
      <td>List</td>
    </tr>
  </tbody>
</table>

This endpoint resolves the values behind a file's `travel_region` field, so it shares
the `files:read` scope.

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
      <td><code>/acc/{account_id}/file_travel_regions</code></td>
      <td><code>files:read</code></td>
      <td>List travel regions</td>
    </tr>
  </tbody>
</table>

## List travel regions

```
GET /acc/{account_id}/file_travel_regions
```

Requires `files:read`. Returns the account's travel regions, position-ordered. No
pagination — the full set is returned.

```bash
curl "https://connect.safariportal.dev/acc/{account_id}/file_travel_regions" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": [
    { "id": "5", "name": "East Africa" },
    { "id": "6", "name": "Southern Africa" }
  ]
}
```

See [Errors](README.md#errors) in the README for the shared error envelope.
