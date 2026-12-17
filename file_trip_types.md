# File Trip Types

Trip types are the account-defined classification values used on files (trips / tour
requests) — e.g. "Guided", "Honeymooner", "Family". Use this endpoint to enumerate the
account's configured trip types — for building pickers and filters — and to look up
the id to send as `trip_type_category_id` when creating or updating a
[file](files.md). The file's own `trip_type` field already embeds the resolved
`{id, name}`, so no lookup is needed just to read it back.

This is a **read-only** API: trip types can only be listed.

All endpoints are nested under `/acc/{account_id}/`. The `{account_id}` must be an
account you are an agent member of; an account you are not a member of returns `404`,
and a token bound to a different account returns `403`.

## The trip type object

```json
{
  "id": "1",
  "name": "Honeymooner"
}
```

### Trip type object fields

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
      <td>Unique identifier — matches the <code>id</code> in a file's <code>trip_type</code> object, and the <code>trip_type_category_id</code> write param</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>string</td>
      <td>Display name (e.g. &quot;Honeymooner&quot;)</td>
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

This endpoint resolves the values behind a file's `trip_type` field, so it shares the
`files:read` scope.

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
      <td><code>/acc/{account_id}/file_trip_types</code></td>
      <td><code>files:read</code></td>
      <td>List trip types</td>
    </tr>
  </tbody>
</table>

## List trip types

```
GET /acc/{account_id}/file_trip_types
```

Requires `files:read`. Returns the account's trip types, position-ordered. No
pagination — the full set is returned.

```bash
curl "https://connect.safariportal.dev/acc/{account_id}/file_trip_types" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": [
    { "id": "1", "name": "Honeymooner" },
    { "id": "2", "name": "Family" }
  ]
}
```

See [Errors](README.md#errors) in the README for the shared error envelope.
