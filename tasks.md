# Tasks

Tasks are to-dos attached to a file (trip / tour request). Each task has an optional
due date, one or more types, tags, and an assignee. Every task belongs to exactly one
file.

Tasks can be listed (with optional filtering), retrieved, and created. There is no
update or delete endpoint — a task's state changes in the app.

All endpoints are nested under `/acc/{account_id}/`. The `{account_id}` must be an
account you are an agent member of; an account you are not a member of returns `404`, and a token bound to a different account returns `403`. A token
sees all tasks for that account (subject to the member being an agent). Requesting a
task that does not exist in the account returns `404`.

## The task object

```json
{
  "id": "301",
  "name": "Send pre-trip welcome email",
  "note": "Include packing list and visa reminders.",
  "types": ["email", "follow-up"],
  "tags": ["vip", "africa"],
  "due_date": "2027-03-15",
  "completed": false,
  "completed_at": null,
  "file_id": "42",
  "assigned_to_id": "11",
  "creator_id": "7",
  "template_id": null,
  "created_at": "2026-06-01T08:00:00.000Z",
  "updated_at": "2026-06-15T12:30:00.000Z"
}
```

### Task object fields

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
      <td>Unique identifier for the task</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>string</td>
      <td>Display name of the task</td>
    </tr>
    <tr>
      <td><code>note</code></td>
      <td>string | null</td>
      <td>Optional free-text note</td>
    </tr>
    <tr>
      <td><code>types</code></td>
      <td>array of strings</td>
      <td>Task type labels. Valid values: <code>email</code>, <code>payments</code>, <code>check-in</code>, <code>follow-up</code>, <code>phone-call</code>, <code>admin</code>, <code>feedback</code></td>
    </tr>
    <tr>
      <td><code>tags</code></td>
      <td>array of strings</td>
      <td>Tags applied to the task</td>
    </tr>
    <tr>
      <td><code>due_date</code></td>
      <td>string | null</td>
      <td>Due date in <code>YYYY-MM-DD</code> format, or <code>null</code> if not set (TBD)</td>
    </tr>
    <tr>
      <td><code>completed</code></td>
      <td>boolean</td>
      <td><code>true</code> if the task has been completed</td>
    </tr>
    <tr>
      <td><code>completed_at</code></td>
      <td>string | null</td>
      <td>ISO 8601 datetime when the task was completed, or <code>null</code></td>
    </tr>
    <tr>
      <td><code>file_id</code></td>
      <td>string</td>
      <td>ID of the file (trip / tour request) this task belongs to</td>
    </tr>
    <tr>
      <td><code>assigned_to_id</code></td>
      <td>string</td>
      <td>ID of the user the task is assigned to — resolve via the <a href="users.md">Users</a> endpoint</td>
    </tr>
    <tr>
      <td><code>creator_id</code></td>
      <td>string</td>
      <td>ID of the user who created the task — resolve via the <a href="users.md">Users</a> endpoint</td>
    </tr>
    <tr>
      <td><code>template_id</code></td>
      <td>string | null</td>
      <td>ID of the task template this task was created from, or <code>null</code></td>
    </tr>
    <tr>
      <td><code>created_at</code></td>
      <td>string (ISO 8601)</td>
      <td>When the task was created</td>
    </tr>
    <tr>
      <td><code>updated_at</code></td>
      <td>string (ISO 8601)</td>
      <td>When the task was last updated</td>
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
      <td><code>tasks:read</code></td>
      <td>List, Get</td>
    </tr>
    <tr>
      <td><code>tasks:write</code></td>
      <td>Create</td>
    </tr>
  </tbody>
</table>

`tasks:write` is offered as its own tick on the consent screen and is granted only if
the user takes it — see [Authentication](authentication.md#authorization-code--pkce).
It does not imply `tasks:read`; the two are independent, and a token can hold either
alone.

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
      <td><code>/acc/{account_id}/tasks</code></td>
      <td><code>tasks:read</code></td>
      <td>List / filter tasks</td>
    </tr>
    <tr>
      <td><code>GET</code></td>
      <td><code>/acc/{account_id}/tasks/{id}</code></td>
      <td><code>tasks:read</code></td>
      <td>Retrieve a task</td>
    </tr>
    <tr>
      <td><code>POST</code></td>
      <td><code>/acc/{account_id}/tasks</code></td>
      <td><code>tasks:write</code></td>
      <td>Create a task on a file</td>
    </tr>
  </tbody>
</table>

## List tasks

```
GET /acc/{account_id}/tasks
```

Requires `tasks:read`. With no filter parameters, returns all tasks for the account
ordered by due date ascending. Supplying any of the filters below narrows the results;
`scope` alone is enough to filter by due-date window. Supports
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
      <td>Due-date / completion window. One of <code>overdue</code>, <code>due-today</code>, <code>due-this-week</code>, <code>upcoming</code>, <code>completed</code>, <code>tbd</code>, <code>active-tasks</code>. When any filter other than <code>scope</code> is supplied without a <code>scope</code>, it defaults to <code>overdue</code>.</td>
    </tr>
    <tr>
      <td><code>completion</code></td>
      <td>string</td>
      <td>Completion filter. One of <code>done</code>, <code>not_done</code>.</td>
    </tr>
    <tr>
      <td><code>order</code></td>
      <td>string</td>
      <td>Sort order. One of <code>due-date-asc</code> (default), <code>due-date-desc</code>, <code>assigned-to-asc</code>, <code>assigned-to-desc</code>, <code>file-asc</code>, <code>file-desc</code>.</td>
    </tr>
    <tr>
      <td><code>assigned_to_ids[]</code></td>
      <td>array of strings</td>
      <td>Filter by assigned user ID. Matches tasks where the user is any of the assignees; <code>assigned_to_id</code> in the response is the main assignee.</td>
    </tr>
    <tr>
      <td><code>file_ids[]</code></td>
      <td>array of strings</td>
      <td>Filter by file (tour request) ID.</td>
    </tr>
    <tr>
      <td><code>types[]</code></td>
      <td>array of strings</td>
      <td>Filter by task type. Valid values: <code>email</code>, <code>payments</code>, <code>check-in</code>, <code>follow-up</code>, <code>phone-call</code>, <code>admin</code>, <code>feedback</code>. Tasks matching any supplied type are returned.</td>
    </tr>
    <tr>
      <td><code>tags[]</code></td>
      <td>array of strings</td>
      <td>Filter by tag.</td>
    </tr>
    <tr>
      <td><code>include_tags</code></td>
      <td>boolean</td>
      <td>When <code>tags[]</code> is supplied: <code>true</code> (default) returns tasks that have <strong>all</strong> of the given tags; <code>false</code> returns tasks that have <strong>none</strong> of them.</td>
    </tr>
  </tbody>
</table>

```bash
curl "https://connect.safariportal.dev/acc/{account_id}/tasks?scope=due-this-week&types[]=email&assigned_to_ids[]=11" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": [
    {
      "id": "301",
      "name": "Send pre-trip welcome email",
      "note": "Include packing list and visa reminders.",
      "types": ["email", "follow-up"],
      "tags": ["vip", "africa"],
      "due_date": "2027-03-15",
      "completed": false,
      "completed_at": null,
      "file_id": "42",
      "assigned_to_id": "11",
      "creator_id": "7",
      "template_id": null,
      "created_at": "2026-06-01T08:00:00.000Z",
      "updated_at": "2026-06-15T12:30:00.000Z"
    }
  ],
  "meta": {
    "total_count": 58,
    "total_pages": 6,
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

## Retrieve a task

```
GET /acc/{account_id}/tasks/{id}
```

Requires `tasks:read`. Returns `404` if the task does not exist or does not belong to
the account.

```bash
curl https://connect.safariportal.dev/acc/{account_id}/tasks/301 \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": {
    "id": "301",
    "name": "Send pre-trip welcome email",
    "note": "Include packing list and visa reminders.",
    "types": ["email", "follow-up"],
    "tags": ["vip", "africa"],
    "due_date": "2027-03-15",
    "completed": false,
    "completed_at": null,
    "file_id": "42",
    "assigned_to_id": "11",
    "creator_id": "7",
    "template_id": null,
    "created_at": "2026-06-01T08:00:00.000Z",
    "updated_at": "2026-06-15T12:30:00.000Z"
  }
}
```

## Create a task

```
POST /acc/{account_id}/tasks
```

Send an `Idempotency-Key` header to make a retry safe — see [Idempotent requests](README.md#idempotent-requests).

Requires `tasks:write`. Files one task on one file. `file_id`, `name` and `due_date`
are required — a task with no due date (`tbd`) can exist in the app but cannot be
created through this endpoint, because the alternative is a dynamic due date computed
from trip events, which is not writable here.

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Type</th>
      <th width="100%">Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>file_id</code> <em>(required)</em></td>
      <td>string</td>
      <td>The file (trip) the task belongs to. Must be a file <strong>you</strong> can see — see below.</td>
    </tr>
    <tr>
      <td><code>name</code> <em>(required)</em></td>
      <td>string</td>
      <td>Up to 255 characters</td>
    </tr>
    <tr>
      <td><code>due_date</code> <em>(required)</em></td>
      <td>string</td>
      <td><code>YYYY-MM-DD</code>. Other parseable date formats are accepted but not guaranteed.</td>
    </tr>
    <tr>
      <td><code>assigned_to_id</code></td>
      <td>string (user id)</td>
      <td>Defaults to the member the token belongs to. Must be an <strong>active</strong> member.</td>
    </tr>
    <tr>
      <td><code>note</code></td>
      <td>string</td>
      <td>Free text</td>
    </tr>
    <tr>
      <td><code>types</code></td>
      <td>array of strings</td>
      <td><code>email</code>, <code>payments</code>, <code>check-in</code>, <code>follow-up</code>, <code>phone-call</code>, <code>admin</code>, <code>feedback</code></td>
    </tr>
    <tr>
      <td><code>tags</code></td>
      <td>array of strings</td>
      <td>Matched exactly, and case-sensitive</td>
    </tr>
  </tbody>
</table>

The body is wrapped in a `task` envelope. A `task` whose values are wrong is a `422`.
A body that carries neither a `task` key nor any recognised task field is a `400` — send
the envelope, but note that top-level task fields are folded into it rather than rejected,
so `{"name": "..."}` reaches the same `422`s as `{"task": {"name": "..."}}`.

**`tags` is an array** — `["vip", "africa"]`, the same shape reads return, on every
resource in this API.

Creating a task with type `email` creates it **without** email content; it cannot be
sent until content is added in the app.

```bash
curl -X POST https://connect.safariportal.dev/acc/{account_id}/tasks \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "task": {
      "file_id": "42",
      "name": "Chase the Kenya deposit",
      "due_date": "2026-08-14",
      "assigned_to_id": "11",
      "types": ["payments", "follow-up"],
      "tags": ["vip"]
    }
  }'
```

**Response `201`** — the full task object, exactly as `GET /tasks/{id}` returns it.

### What create returns without `tasks:read`

Echoing the record back is a **read**. A token holding `tasks:write` without
`tasks:read` therefore receives only the new task's id:

```json
{ "data": { "id": "301" } }
```

The id is always returned, so a write-only client can still reference what it created.
Add `tasks:read` to the grant to get the full task back instead. The same rule applies
to [contacts](contacts.md) and [files](files.md).

### Refusals

Every refusal below is a `422` carrying the reason in `errors.description`, phrased in
the field names you sent rather than the columns they land in.

<table>
  <thead>
    <tr>
      <th><code>errors.description</code></th>
      <th width="100%">Cause</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>File This field is required</code></td>
      <td>No <code>file_id</code></td>
    </tr>
    <tr>
      <td><code>Name This field is required</code></td>
      <td>No <code>name</code>, or an empty one</td>
    </tr>
    <tr>
      <td><code>Due date This field is required and Due date conditions This field is required</code></td>
      <td>No <code>due_date</code>, or one that does not parse as a date</td>
    </tr>
    <tr>
      <td><code>File must be accessible to you in this account</code></td>
      <td>The file is in another account, is deleted, or is one your membership does not reach — a consultant sees only the files they consult on, and can write to exactly the files they can read</td>
    </tr>
    <tr>
      <td><code>Assigned to must be an active member of this account</code></td>
      <td>Unknown user id, or a member deactivated in this account or globally. The caller is <strong>never</strong> substituted in: an id naming nobody is refused, not quietly replaced</td>
    </tr>
    <tr>
      <td><code>Task Type is invalid</code></td>
      <td>A value in <code>types</code> outside the list above</td>
    </tr>
  </tbody>
</table>

Values must have the shapes the table above documents. A value of the wrong shape (an object
where a scalar belongs, a bare string where an array belongs) is **dropped** before processing,
as if the field had not been sent — so a wrongly-shaped optional field is silently ignored, and
a wrongly-shaped required field reports as missing.

A token without `tasks:write` gets `403`, and a member who is not an agent of the
account gets `404` — the same gates the read endpoints apply.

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
      <td><code>201</code></td>
      <td>The task was created</td>
    </tr>
    <tr>
      <td><code>400</code></td>
      <td>The body carries neither a <code>task</code> key nor any recognised task field</td>
    </tr>
    <tr>
      <td><code>403</code></td>
      <td>The token lacks the <code>tasks:read</code> / <code>tasks:write</code> scope</td>
    </tr>
    <tr>
      <td><code>404</code></td>
      <td>The task does not exist or belongs to a different account</td>
    </tr>
    <tr>
      <td><code>422</code></td>
      <td>The task could not be created — see the refusals above</td>
    </tr>
  </tbody>
</table>
