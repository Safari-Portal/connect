# File Stages

Stages are the pipeline steps a file (trip / tour request) moves through. Each stage
belongs to a pipeline — typically `leads` or `planning`. Use this endpoint to resolve the
`stage_id` returned on a [file](files.md) into a name.

This is a **read-only** API: stages can only be listed.

All endpoints are nested under `/acc/{account_id}/`. The `{account_id}` must be an
account you are an agent member of; an account you are not a member of returns `404`,
and a token bound to a different account returns `403`.

## The stage object

```json
{
  "id": "3",
  "name": "Proposal Sent",
  "pipeline": "planning"
}
```

### Stage object fields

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
      <td>Unique identifier — matches the <code>stage_id</code> on a file</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>string</td>
      <td>Display name (e.g. &quot;Proposal Sent&quot;)</td>
    </tr>
    <tr>
      <td><code>pipeline</code></td>
      <td>string</td>
      <td>The pipeline the stage belongs to — typically <code>leads</code> or <code>planning</code></td>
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

This endpoint resolves ids that appear on files, so it shares the `files:read` scope.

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
      <td><code>/acc/{account_id}/file_stages</code></td>
      <td><code>files:read</code></td>
      <td>List stages</td>
    </tr>
  </tbody>
</table>

## List stages

```
GET /acc/{account_id}/file_stages
```

Requires `files:read`. Returns the account's stages ordered by pipeline then position
(so the array order reflects each stage's position within its pipeline). No pagination.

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
      <td><code>pipeline</code></td>
      <td>string</td>
      <td>Optional. Filters to a pipeline (e.g. <code>leads</code>, <code>planning</code>). An unrecognized value returns an empty list.</td>
    </tr>
  </tbody>
</table>

```bash
curl "https://connect.safariportal.dev/acc/{account_id}/file_stages?pipeline=planning" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": [
    { "id": "3", "name": "Planning",      "pipeline": "planning" },
    { "id": "4", "name": "Proposal Sent", "pipeline": "planning" }
  ]
}
```

See [Errors](README.md#errors) in the README for the shared error envelope.
