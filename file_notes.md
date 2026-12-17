# File Notes

Notes are the internal team notes on a file (trip / tour request) — the same notes shown on
the file's **Notes** tab in the app. They are never shown to travelers.

Notes can be listed, retrieved, and added. There is no update or delete.

Notes are nested under a file: `/acc/{account_id}/files/{file_id}/notes`. The
`{account_id}` must be an account you are an agent member of; an account you are not a
member of returns `404`, and a token bound to a different account returns `403`. The
`{file_id}` must be a file you can see in that account — a file that does not exist, or one
you are not permitted to view, returns `404` (the same visibility rules as
[Files](files.md)).

## The note object

```json
{
  "id": "981",
  "file_id": "42",
  "content": "<p>Client prefers a private vehicle in the Mara.</p>",
  "author_id": "11",
  "created_at": "2026-10-16T09:30:00.000Z",
  "updated_at": "2026-10-16T09:30:00.000Z"
}
```

### Note object fields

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
      <td>Unique identifier for the note</td>
    </tr>
    <tr>
      <td><code>file_id</code></td>
      <td>string</td>
      <td>ID of the file (trip / tour request) this note belongs to</td>
    </tr>
    <tr>
      <td><code>content</code></td>
      <td>string</td>
      <td>The note body. Notes written in the app are HTML from its rich-text editor; notes added through this API hold exactly what was sent</td>
    </tr>
    <tr>
      <td><code>author_id</code></td>
      <td>string</td>
      <td>ID of the user who wrote the note — resolve via the <a href="users.md">Users</a> endpoint</td>
    </tr>
    <tr>
      <td><code>created_at</code></td>
      <td>string (ISO 8601)</td>
      <td>When the note was written</td>
    </tr>
    <tr>
      <td><code>updated_at</code></td>
      <td>string (ISO 8601)</td>
      <td>When the note was last edited</td>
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
      <td>Create</td>
    </tr>
  </tbody>
</table>

Notes reuse the [Files](files.md) scopes: a token that can read a file can read its notes,
and a token that can write files can add notes to them.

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
      <td><code>/acc/{account_id}/files/{file_id}/notes</code></td>
      <td><code>files:read</code></td>
      <td>List a file's notes</td>
    </tr>
    <tr>
      <td><code>GET</code></td>
      <td><code>/acc/{account_id}/files/{file_id}/notes/{id}</code></td>
      <td><code>files:read</code></td>
      <td>Retrieve a note</td>
    </tr>
    <tr>
      <td><code>POST</code></td>
      <td><code>/acc/{account_id}/files/{file_id}/notes</code></td>
      <td><code>files:write</code></td>
      <td>Add a note to a file</td>
    </tr>
  </tbody>
</table>

## List a file's notes

```
GET /acc/{account_id}/files/{file_id}/notes
```

Requires `files:read`. Returns the file's notes ordered newest first (by `created_at`
descending). Supports [pagination](README.md#pagination) via `page` and `limit`.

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
curl "https://connect.safariportal.dev/acc/{account_id}/files/{file_id}/notes" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": [
    {
      "id": "981",
      "file_id": "42",
      "content": "<p>Client prefers a private vehicle in the Mara.</p>",
      "author_id": "11",
      "created_at": "2026-10-16T09:30:00.000Z",
      "updated_at": "2026-10-16T09:30:00.000Z"
    }
  ],
  "meta": {
    "total_count": 1,
    "total_pages": 1,
    "current_page": 1,
    "current_count": 1,
    "next_page": null,
    "prev_page": null,
    "first_page": true,
    "last_page": true,
    "out_of_range": false
  }
}
```

## Retrieve a note

```
GET /acc/{account_id}/files/{file_id}/notes/{id}
```

Requires `files:read`. Returns `{ "data": <note> }`. A note that belongs to a different
file returns `404`.

## Add a note to a file

```
POST /acc/{account_id}/files/{file_id}/notes
```

Send an `Idempotency-Key` header to make a retry safe — see [Idempotent requests](README.md#idempotent-requests).

Requires `files:write`, and the authorizing member must be allowed to edit the file. The
note is authored by the member the token belongs to.

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Type</th>
      <th>Required</th>
      <th width="100%">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>content</code></td>
      <td>string</td>
      <td>yes</td>
      <td>The note body — HTML or plain text, stored as sent. Must not be blank</td>
    </tr>
  </tbody>
</table>

```bash
curl -X POST "https://connect.safariportal.dev/acc/{account_id}/files/{file_id}/notes" \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{ "note": { "content": "Client prefers a private vehicle in the Mara." } }'
```

**Response `201`** — `{ "data": <note> }` for a token that also holds `files:read`;
otherwise `{ "data": { "id": "981" } }`, since echoing the record back is a read.

See [Errors](README.md#errors) and [Pagination](README.md#pagination) in the README for
shared conventions.

<table>
  <thead>
    <tr>
      <th>Status</th>
      <th width="100%">Meaning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>200</code></td>
      <td>Success (list, retrieve)</td>
    </tr>
    <tr>
      <td><code>201</code></td>
      <td>Note created</td>
    </tr>
    <tr>
      <td><code>400</code></td>
      <td>The body has no <code>note</code> object</td>
    </tr>
    <tr>
      <td><code>403</code></td>
      <td>The token lacks the required scope, or the member may not edit the file</td>
    </tr>
    <tr>
      <td><code>404</code></td>
      <td>The file or note does not exist, belongs to a different account, or you may not see it</td>
    </tr>
    <tr>
      <td><code>422</code></td>
      <td><code>content</code> is blank</td>
    </tr>
  </tbody>
</table>
