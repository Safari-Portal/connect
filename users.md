# Users

Users are the team members (agents / consultants) who belong to an account. This
resource is **read-only**: users can be listed and retrieved. There are no create or
update endpoints.

**Primary use:** resolve the user ids returned by other endpoints — `consultant_id` on
[files](files.md), and `assigned_to_id` / `creator_id` on [tasks](tasks.md) — to names
and email addresses.

All endpoints are nested under `/acc/{account_id}/`. The `{account_id}` must be an
account you are an agent member of; an account you are not a member of returns `404`, and a token bound to a different account returns `403`. Requesting
a user who is not a member of the account returns `404`.

## The user object

```json
{
  "id": "11",
  "name": "Alice Kamau",
  "email": "alice@safarico.example"
}
```

### User object fields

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
      <td>Unique identifier for the user</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>string</td>
      <td>Full name of the user</td>
    </tr>
    <tr>
      <td><code>email</code></td>
      <td>string</td>
      <td>Email address of the user</td>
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
      <td><code>users:read</code></td>
      <td>List, Get</td>
    </tr>
  </tbody>
</table>

There are no write scopes. This API is read-only.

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
      <td><code>/acc/{account_id}/users</code></td>
      <td><code>users:read</code></td>
      <td>List users</td>
    </tr>
    <tr>
      <td><code>GET</code></td>
      <td><code>/acc/{account_id}/users/{id}</code></td>
      <td><code>users:read</code></td>
      <td>Retrieve a user</td>
    </tr>
  </tbody>
</table>

## List users

```
GET /acc/{account_id}/users
```

Requires `users:read`. Returns all team members for the account ordered by name.
Supports [pagination](README.md#pagination) via `page` and `limit`.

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
curl "https://connect.safariportal.dev/acc/{account_id}/users?page=1&limit=10" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": [
    {
      "id": "7",
      "name": "Bob Osei",
      "email": "bob@safarico.example"
    },
    {
      "id": "11",
      "name": "Alice Kamau",
      "email": "alice@safarico.example"
    }
  ],
  "meta": {
    "total_count": 8,
    "total_pages": 1,
    "current_page": 1,
    "current_count": 8,
    "next_page": null,
    "prev_page": null,
    "first_page": true,
    "last_page": true,
    "out_of_range": false
  }
}
```

## Retrieve a user

```
GET /acc/{account_id}/users/{id}
```

Requires `users:read`. Returns `404` if the user does not exist or is not a member of
the account.

```bash
curl https://connect.safariportal.dev/acc/{account_id}/users/11 \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": {
    "id": "11",
    "name": "Alice Kamau",
    "email": "alice@safarico.example"
  }
}
```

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
      <td>Success</td>
    </tr>
    <tr>
      <td><code>403</code></td>
      <td>The token lacks the <code>users:read</code> scope</td>
    </tr>
    <tr>
      <td><code>404</code></td>
      <td>The user does not exist or is not a member of the account</td>
    </tr>
  </tbody>
</table>
