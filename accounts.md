# Accounts

The Accounts endpoint is the **discovery entry point** for the Connect API. It returns
the agent accounts the authenticated token may act on. Call it first to learn the
`{account_id}` values used in every other resource path.

A token bound to a single account lists only that account. Tokens issued with a broader
scope list all accounts the user is an agent member of.

## Endpoint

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
      <td><code>/accounts</code></td>
      <td>—</td>
      <td>List accessible accounts</td>
    </tr>
  </tbody>
</table>

`GET /accounts` requires a valid bearer token but **no specific scope**. It is not
nested under `/acc/{account_id}/`.

## List accounts

```
GET /accounts
```

Returns all agent accounts the token may act on. No pagination — the list is bounded by
the number of accounts associated with the token.

```bash
curl https://connect.safariportal.dev/accounts \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": [
    {
      "id": "7",
      "name": "Acacia Travel",
      "created_at": "2024-03-10T09:00:00.000Z"
    },
    {
      "id": "19",
      "name": "Savanna Expeditions",
      "created_at": "2025-01-22T14:30:00.000Z"
    }
  ]
}
```

### Account object fields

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
      <td>The account identifier — use this as <code>{account_id}</code> in all resource paths</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>string</td>
      <td>Display name of the account</td>
    </tr>
    <tr>
      <td><code>created_at</code></td>
      <td>string (ISO 8601)</td>
      <td>When the account was created</td>
    </tr>
  </tbody>
</table>

## Errors

<table>
  <thead>
    <tr>
      <th>Status</th>
      <th width="100%">Meaning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>401</code></td>
      <td>Missing, expired, or invalid access token (<code>WWW-Authenticate: Bearer</code> is returned)</td>
    </tr>
  </tbody>
</table>

See [Errors](README.md#errors) in the README for the shared error envelope format.
