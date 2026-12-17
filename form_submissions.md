# Form Submissions

A submission is one completed [form](forms.md) — the answers a single traveler filled in and
submitted. Every submission is tied to a [Contact](contacts.md) (found or created at submit time)
and, when the form was assigned to a file, to a [file / trip](files.md) (`TourRequest`). Each
submission carries a `responses` array — one entry per answered field.

This is a **read-only** API. Submissions can be listed (per form or per contact) and retrieved.
There are no create or update endpoints.

All endpoints are nested under `/acc/{account_id}/`. The `{account_id}` must be an account you are
an agent member of; an account you are not a member of returns `404`, and a token bound to a
different account returns `403`. A form, contact, or submission that does not exist in that
account returns `404`.

## The submission object

The same submission object is used by all three endpoints — the list endpoints wrap it in
`data: [...]` with pagination `meta`, and the retrieve endpoint wraps it in `data: {...}`. The
nested `responses` array is included in every case.

```json
{
  "id": "9001",
  "form_id": "42",
  "contact_id": "301",
  "file_id": "88",
  "submitted_at": "2026-06-15T09:12:00.000Z",
  "updated_at": "2026-06-15T09:12:00.000Z",
  "attribution": {
    "utm_source": "google",
    "utm_medium": "cpc",
    "utm_campaign": "spring-safari",
    "utm_term": null,
    "utm_content": null,
    "gclid": "Cj0KCQjw",
    "fbclid": null,
    "msclkid": null,
    "referrer": "https://www.google.com/",
    "landing_page": "https://example.com/safaris?utm_source=google&utm_medium=cpc"
  },
  "responses": [
    {
      "element_id": "wfe_1111aaaa2222",
      "label": "First name",
      "type": "string",
      "mapped_to": "first_name",
      "value": "Ada"
    },
    {
      "element_id": "wfe_3333bbbb4444",
      "label": "Interests",
      "type": "array",
      "mapped_to": null,
      "value": ["Safari", "Beach"]
    },
    {
      "element_id": "wfe_5555cccc6666",
      "label": "Passport",
      "type": "file",
      "mapped_to": "passport_file",
      "value": { "filename": "passport.pdf", "url": "https://…signed…" }
    }
  ]
}
```

### Submission object fields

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
      <td>Unique identifier for the submission</td>
    </tr>
    <tr>
      <td><code>form_id</code></td>
      <td>string</td>
      <td>ID of the form that was submitted — resolve via the <a href="forms.md">Forms</a> endpoint</td>
    </tr>
    <tr>
      <td><code>contact_id</code></td>
      <td>string</td>
      <td>ID of the contact this submission belongs to — resolve via the <a href="contacts.md">Contacts</a> endpoint</td>
    </tr>
    <tr>
      <td><code>file_id</code></td>
      <td>string | null</td>
      <td>ID of the file (trip / tour request) this submission is tied to, or <code>null</code> when the submission is not assigned to a file — resolve via the <a href="files.md">Files</a> endpoint</td>
    </tr>
    <tr>
      <td><code>submitted_at</code></td>
      <td>string (ISO 8601)</td>
      <td>When the submission was submitted</td>
    </tr>
    <tr>
      <td><code>updated_at</code></td>
      <td>string (ISO 8601)</td>
      <td>When the submission was last updated</td>
    </tr>
    <tr>
      <td><code>attribution</code></td>
      <td>object</td>
      <td>Where the submitter came from — see <a href="#attribution-object">Attribution object</a> below</td>
    </tr>
    <tr>
      <td><code>responses</code></td>
      <td>array</td>
      <td>One entry per answered field — see <a href="#response-object">Response object</a> below</td>
    </tr>
  </tbody>
</table>

### Attribution object

Captured when the form is opened from a link carrying UTM tags or an ad click ID, or reached from another site. Embedded forms capture it only through the responsive widget (`embed.js`), which also remembers a visitor's first touch for 30 days when the script is on every page of the site. Every key is always present; a value is `null` when it wasn't captured.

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
      <td><code>utm_source</code></td>
      <td>string | null</td>
      <td><code>utm_source</code> tag</td>
    </tr>
    <tr>
      <td><code>utm_medium</code></td>
      <td>string | null</td>
      <td><code>utm_medium</code> tag</td>
    </tr>
    <tr>
      <td><code>utm_campaign</code></td>
      <td>string | null</td>
      <td><code>utm_campaign</code> tag</td>
    </tr>
    <tr>
      <td><code>utm_term</code></td>
      <td>string | null</td>
      <td><code>utm_term</code> tag</td>
    </tr>
    <tr>
      <td><code>utm_content</code></td>
      <td>string | null</td>
      <td><code>utm_content</code> tag</td>
    </tr>
    <tr>
      <td><code>gclid</code></td>
      <td>string | null</td>
      <td>Google Ads click ID</td>
    </tr>
    <tr>
      <td><code>fbclid</code></td>
      <td>string | null</td>
      <td>Meta click ID</td>
    </tr>
    <tr>
      <td><code>msclkid</code></td>
      <td>string | null</td>
      <td>Microsoft Ads click ID</td>
    </tr>
    <tr>
      <td><code>referrer</code></td>
      <td>string | null</td>
      <td>The external page that sent the visitor</td>
    </tr>
    <tr>
      <td><code>landing_page</code></td>
      <td>string | null</td>
      <td>The page where the visit was captured (the first page of a remembered first touch), with its query string</td>
    </tr>
  </tbody>
</table>

### Response object

Each entry in `responses` is a single answer, captured as a snapshot at submit time.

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
      <td><code>element_id</code></td>
      <td>string</td>
      <td>Identifier (<code>wfe_…</code>) of the form input this answer came from. The same input yields the same <code>element_id</code> across submissions, so you can align answers to the same question</td>
    </tr>
    <tr>
      <td><code>label</code></td>
      <td>string</td>
      <td>The field's label, as captured at submit time</td>
    </tr>
    <tr>
      <td><code>type</code></td>
      <td>string</td>
      <td>The answer's value type: <code>string</code>, <code>text</code>, <code>integer</code>, <code>boolean</code>, <code>date</code>, <code>array</code>, <code>file</code></td>
    </tr>
    <tr>
      <td><code>mapped_to</code></td>
      <td>string | null</td>
      <td>The Contact or file field this answer synced to (e.g. <code>first_name</code>, <code>passport_file</code>), or <code>null</code></td>
    </tr>
    <tr>
      <td><code>value</code></td>
      <td>varies</td>
      <td>The answer. A scalar for string/text/integer/boolean/date, a JSON array for array answers, a file object (below) for file answers, or <code>null</code></td>
    </tr>
  </tbody>
</table>

> **File responses.** When `type` is `file`, `value` is an object `{ "filename": …, "url": … }`,
> where `url` is a **signed, expiring** download link, or `null` when no file was attached. Fetch
> the file promptly — the URL is not stable.

## Behavior notes

- **Only completed submissions appear.** Submissions that require email verification and have not
  been verified are hidden; the API exposes only completed (email-verified) submissions.
- **Responses are self-contained snapshots.** Each response carries its own `label`, `type`,
  `mapped_to`, and `value`, captured at submit time — you do not need the form definition to
  interpret a submission. (Because they are a snapshot, a response reflects the form as it was
  when submitted, which may differ from the form's current state if it was later edited.)
- **A submission outlives its form.** A submission still appears even if its form was later
  soft-deleted.
- **Ordering.** Lists are ordered newest first (by `submitted_at` / `created_at` descending, then
  `id` descending) and are [paginated](README.md#pagination). Within a submission, `responses`
  follow the form's display order as it was at submission time.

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
      <td><code>forms:read</code></td>
      <td>List, Get</td>
    </tr>
  </tbody>
</table>

There are no write scopes. This API is read-only. The same `forms:read` scope also governs the
[Forms](forms.md) endpoint.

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
      <td><code>/acc/{account_id}/forms/{form_id}/submissions</code></td>
      <td><code>forms:read</code></td>
      <td>List a form's submissions</td>
    </tr>
    <tr>
      <td><code>GET</code></td>
      <td><code>/acc/{account_id}/contacts/{contact_id}/form_submissions</code></td>
      <td><code>forms:read</code></td>
      <td>List a contact's submissions</td>
    </tr>
    <tr>
      <td><code>GET</code></td>
      <td><code>/acc/{account_id}/form_submissions/{id}</code></td>
      <td><code>forms:read</code></td>
      <td>Retrieve a submission</td>
    </tr>
  </tbody>
</table>

## List a form's submissions

```
GET /acc/{account_id}/forms/{form_id}/submissions
```

Requires `forms:read`. Returns the form's submissions ordered newest first, each with its nested
`responses`. Supports [pagination](README.md#pagination) via `page` and `limit`. Returns `404` if
the form does not exist or belongs to another account.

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
curl "https://connect.safariportal.dev/acc/{account_id}/forms/42/submissions?page=1&limit=10" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": [
    {
      "id": "9001",
      "form_id": "42",
      "contact_id": "301",
      "file_id": "88",
      "submitted_at": "2026-06-15T09:12:00.000Z",
      "updated_at": "2026-06-15T09:12:00.000Z",
      "attribution": {
        "utm_source": "google",
        "utm_medium": "cpc",
        "utm_campaign": "spring-safari",
        "utm_term": null,
        "utm_content": null,
        "gclid": "Cj0KCQjw",
        "fbclid": null,
        "msclkid": null,
        "referrer": "https://www.google.com/",
        "landing_page": "https://example.com/safaris?utm_source=google&utm_medium=cpc"
      },
      "responses": [
        {
          "element_id": "wfe_1111aaaa2222",
          "label": "First name",
          "type": "string",
          "mapped_to": "first_name",
          "value": "Ada"
        },
        {
          "element_id": "wfe_5555cccc6666",
          "label": "Passport",
          "type": "file",
          "mapped_to": "passport_file",
          "value": { "filename": "passport.pdf", "url": "https://…signed…" }
        }
      ]
    }
  ],
  "meta": {
    "total_count": 12,
    "total_pages": 2,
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

## List a contact's submissions

```
GET /acc/{account_id}/contacts/{contact_id}/form_submissions
```

Requires `forms:read`. Returns the submissions belonging to a single contact, ordered newest
first, each with its nested `responses`. Supports [pagination](README.md#pagination) via `page`
and `limit`. Returns `404` if the contact does not exist or belongs to another account. The
response shape is identical to the per-form listing above.

```bash
curl "https://connect.safariportal.dev/acc/{account_id}/contacts/301/form_submissions?page=1&limit=10" \
  -H "Authorization: Bearer <access_token>"
```

## Retrieve a submission

```
GET /acc/{account_id}/form_submissions/{id}
```

Requires `forms:read`. Returns one submission with its full `responses` array. Returns `404` if
the submission does not exist, belongs to another account, or is not visible.

```bash
curl https://connect.safariportal.dev/acc/{account_id}/form_submissions/9001 \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": {
    "id": "9001",
    "form_id": "42",
    "contact_id": "301",
    "file_id": "88",
    "submitted_at": "2026-06-15T09:12:00.000Z",
    "updated_at": "2026-06-15T09:12:00.000Z",
    "attribution": {
      "utm_source": "google",
      "utm_medium": "cpc",
      "utm_campaign": "spring-safari",
      "utm_term": null,
      "utm_content": null,
      "gclid": "Cj0KCQjw",
      "fbclid": null,
      "msclkid": null,
      "referrer": "https://www.google.com/",
      "landing_page": "https://example.com/safaris?utm_source=google&utm_medium=cpc"
    },
    "responses": [
      {
        "element_id": "wfe_1111aaaa2222",
        "label": "First name",
        "type": "string",
        "mapped_to": "first_name",
        "value": "Ada"
      },
      {
        "element_id": "wfe_3333bbbb4444",
        "label": "Interests",
        "type": "array",
        "mapped_to": null,
        "value": ["Safari", "Beach"]
      },
      {
        "element_id": "wfe_5555cccc6666",
        "label": "Passport",
        "type": "file",
        "mapped_to": "passport_file",
        "value": { "filename": "passport.pdf", "url": "https://…signed…" }
      }
    ]
  }
}
```

See [Errors](README.md#errors) and [Pagination](README.md#pagination) in the README for shared
conventions.
