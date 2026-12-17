# Invoices

Invoices are financial documents attached to a file (trip / tour request). Each invoice
tracks amounts, payment status, and one or more payments (receivables and refunds).

This is a **read-only** API. Invoices can be listed and retrieved. There are no create
or update endpoints.

All endpoints are nested under `/acc/{account_id}/`. The `{account_id}` must be an
account you are an agent member of; an account you are not a member of returns `404`, and a token bound to a different account returns `403`. If an
invoice does not exist in that account, or is not visible to the member, the endpoint
returns `404`. Visibility is governed by the member's financials permissions: consultants
with no financials access see an empty list and get `404` on individual lookups; owners
and managers with full financials access see all invoices in the account. An invoice
without a payment processor and an enabled payment method cannot be shared yet, so it is
left out of the list and returns `404` until payments are set up.

> **Money values.** All monetary amounts in this API — `total_amount`, `amount_paid`,
> `balance_due`, and `amount` on individual payments — are integers in **minor units
> (cents)**, paired with an ISO 4217 `currency` string. For example, USD 1,050.00 is
> represented as `105000` with `"currency": "USD"`.

## The invoice object

### List shape

```json
{
  "id": "9",
  "number": "INV-1007",
  "status": "partially_paid",
  "file_id": "42",
  "currency": "USD",
  "total_amount": 525000,
  "created_at": "2026-03-10T09:00:00.000Z",
  "updated_at": "2026-06-15T14:22:00.000Z"
}
```

### Show shape

The retrieve endpoint returns everything above plus four additional fields:

```json
{
  "id": "9",
  "number": "INV-1007",
  "status": "partially_paid",
  "file_id": "42",
  "currency": "USD",
  "total_amount": 525000,
  "created_at": "2026-03-10T09:00:00.000Z",
  "updated_at": "2026-06-15T14:22:00.000Z",
  "primary_contact_id": "101",
  "amount_paid": 262500,
  "balance_due": 262500,
  "payments": [
    {
      "id": "55",
      "direction": "receivable",
      "amount": 262500,
      "currency": "USD",
      "amount_gross": 262500,
      "fees": 7643,
      "amount_net": 254857,
      "settlement_currency": "USD",
      "status": "paid",
      "due_date": "2026-04-01",
      "paid_at": "2026-03-28T11:05:00.000Z"
    },
    {
      "id": "56",
      "direction": "receivable",
      "amount": 262500,
      "currency": "USD",
      "amount_gross": null,
      "fees": null,
      "amount_net": null,
      "settlement_currency": null,
      "status": "planned",
      "due_date": "2026-07-01",
      "paid_at": null
    }
  ]
}
```

### Invoice object fields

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
      <td>Unique identifier for the invoice</td>
    </tr>
    <tr>
      <td><code>number</code></td>
      <td>string</td>
      <td>Human-readable invoice number (e.g. <code>&quot;INV-1007&quot;</code>)</td>
    </tr>
    <tr>
      <td><code>status</code></td>
      <td>string</td>
      <td>One of <code>draft</code>, <code>not_paid</code>, <code>partially_paid</code>, <code>paid_in_full</code>, <code>voided</code></td>
    </tr>
    <tr>
      <td><code>file_id</code></td>
      <td>string</td>
      <td>ID of the file (trip / tour request) this invoice belongs to — resolve via the <a href="files.md">Files</a> endpoint</td>
    </tr>
    <tr>
      <td><code>currency</code></td>
      <td>string</td>
      <td>ISO 4217 currency code (e.g. <code>&quot;USD&quot;</code>)</td>
    </tr>
    <tr>
      <td><code>total_amount</code></td>
      <td>integer | null</td>
      <td>Invoice total as billed, before refunds, in minor units (cents). May be <code>null</code> on a draft with no payments yet.</td>
    </tr>
    <tr>
      <td><code>created_at</code></td>
      <td>string (ISO 8601)</td>
      <td>When the invoice was created</td>
    </tr>
    <tr>
      <td><code>updated_at</code></td>
      <td>string (ISO 8601)</td>
      <td>When the invoice was last updated</td>
    </tr>
  </tbody>
</table>

The following four fields are **only present on the retrieve (show) endpoint**:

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
      <td><code>primary_contact_id</code></td>
      <td>string | null</td>
      <td>ID of the primary customer contact — resolve via the <a href="contacts.md">Contacts</a> endpoint</td>
    </tr>
    <tr>
      <td><code>amount_paid</code></td>
      <td>integer</td>
      <td>Paid receivables less refunds already paid out, in minor units (cents). Negative if refunds exceed receipts.</td>
    </tr>
    <tr>
      <td><code>balance_due</code></td>
      <td>integer</td>
      <td>Outstanding balance in minor units (cents). Negative when an unpaid refund is owed to the client. Zero can also mean an unpaid receivable and an unpaid refund of the same size cancelling out, not only that nothing is outstanding.</td>
    </tr>
    <tr>
      <td><code>payments</code></td>
      <td>array</td>
      <td>The invoice's payments — see <a href="#payment-object">Payment object</a> below</td>
    </tr>
  </tbody>
</table>

> **Arithmetic note.** Do not treat `amount_paid + balance_due = total_amount` as a
> closed identity. On discounted invoices, `amount_paid` is the raw paid total while
> `balance_due` is discount-aware, so the three values need not sum consistently.
> Refunds split the same way: one already paid out nets off `amount_paid`, one still
> owed nets off `balance_due`. Either field can go negative.

### Payment object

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
      <td>Unique identifier for the payment</td>
    </tr>
    <tr>
      <td><code>direction</code></td>
      <td>string</td>
      <td><code>receivable</code> (incoming payment) or <code>refund</code> (outgoing refund)</td>
    </tr>
    <tr>
      <td><code>amount</code></td>
      <td>integer</td>
      <td>Amount billed, in minor units (cents) of <code>currency</code></td>
    </tr>
    <tr>
      <td><code>currency</code></td>
      <td>string</td>
      <td>ISO 4217 currency code</td>
    </tr>
    <tr>
      <td><code>amount_gross</code></td>
      <td>integer | null</td>
      <td>Settled amount before processing fees, in minor units of <code>settlement_currency</code>. <code>null</code> until the payment settles.</td>
    </tr>
    <tr>
      <td><code>fees</code></td>
      <td>integer | null</td>
      <td>Processing fees taken from the settled amount, in minor units of <code>settlement_currency</code>. <code>0</code> when none were charged, <code>null</code> until the payment settles.</td>
    </tr>
    <tr>
      <td><code>amount_net</code></td>
      <td>integer | null</td>
      <td>Settled amount after fees (<code>amount_gross</code> less <code>fees</code>), in minor units of <code>settlement_currency</code>. <code>null</code> until the payment settles.</td>
    </tr>
    <tr>
      <td><code>settlement_currency</code></td>
      <td>string | null</td>
      <td>ISO 4217 code the payment settled in. It can differ from <code>currency</code> when the processor converted the payment. <code>null</code> until the payment settles.</td>
    </tr>
    <tr>
      <td><code>status</code></td>
      <td>string</td>
      <td>One of <code>planned</code>, <code>pending</code>, <code>paid</code>, <code>failed</code>, <code>voided</code></td>
    </tr>
    <tr>
      <td><code>due_date</code></td>
      <td>string (ISO date) | null</td>
      <td>Due date in <code>YYYY-MM-DD</code> format, or <code>null</code> if not set</td>
    </tr>
    <tr>
      <td><code>paid_at</code></td>
      <td>string (ISO 8601) | null</td>
      <td>When the payment was marked paid, or <code>null</code> if not yet paid</td>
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
      <td><code>financials:read</code></td>
      <td>List, Get</td>
    </tr>
  </tbody>
</table>

There are no write scopes. This API is read-only. `financials:read` covers invoices **and**
expenses: the two were once separate scopes, but no permission state can tell them apart —
both are governed by the same `financials_*` member permissions — so they are one scope.

### Financial access

`financials:read` is the token's half of the gate; the authorizing member's financial
permission is the other half, and the lower of the two wins. Access level decides which
records exist for you: all files, only your own, or the files you are sales consultant on.
A member with no financial access sees an empty list, and `404` on any individual lookup.

That `404` is the same answer a record outside your access level gives, and the same one an
id that never existed gives — so it reveals nothing about which records are there.

Note that the financials **capabilities** — CSV export, statistics, Flowbrite — are not
financial access. A member holding only those sees an empty list like any other member
without access.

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
      <td><code>/acc/{account_id}/invoices</code></td>
      <td><code>financials:read</code></td>
      <td>List invoices</td>
    </tr>
    <tr>
      <td><code>GET</code></td>
      <td><code>/acc/{account_id}/invoices/{id}</code></td>
      <td><code>financials:read</code></td>
      <td>Retrieve an invoice</td>
    </tr>
  </tbody>
</table>

## List invoices

```
GET /acc/{account_id}/invoices
```

Requires `financials:read`. Returns the invoices visible to the member, ordered newest
first (by `created_at` descending, then `id` descending). Returns invoice fields only —
payments are not included in the list response. Supports
[pagination](README.md#pagination) via `page` and `limit`.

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
      <td><code>file_id</code></td>
      <td>Only invoices on this file</td>
    </tr>
    <tr>
      <td><code>status</code></td>
      <td>Comma-separated statuses, matching any of them: <code>draft</code>, <code>not_paid</code>, <code>partially_paid</code>, <code>paid_in_full</code>, <code>voided</code></td>
    </tr>
    <tr>
      <td><code>contact_id</code></td>
      <td>Only invoices whose primary customer (<code>primary_contact_id</code>) is this contact</td>
    </tr>
    <tr>
      <td><code>outstanding</code></td>
      <td><code>true</code>: only invoices with money still to move — at least one <code>planned</code> or <code>pending</code> payment, due date or not</td>
    </tr>
    <tr>
      <td><code>overdue</code></td>
      <td><code>true</code>: only invoices with a <code>planned</code> or <code>pending</code> payment past its due date</td>
    </tr>
    <tr>
      <td><code>due_from</code></td>
      <td>ISO date (<code>YYYY-MM-DD</code>): only invoices with a <code>planned</code> or <code>pending</code> payment due on or after it</td>
    </tr>
    <tr>
      <td><code>due_to</code></td>
      <td>ISO date: only invoices with a <code>planned</code> or <code>pending</code> payment due on or before it</td>
    </tr>
    <tr>
      <td><code>paid_from</code></td>
      <td>ISO date: only invoices with a <code>paid</code> payment paid on or after it</td>
    </tr>
    <tr>
      <td><code>paid_to</code></td>
      <td>ISO date: only invoices with a <code>paid</code> payment paid on or before it</td>
    </tr>
  </tbody>
</table>

Filters combine (all must match) and only ever narrow the invoices the member can see. Apart from
`status`, the names match the `list_invoices` MCP tool's arguments. A payment with no due date or payment date
matches no date window, and each window asks that *some* payment fall inside it. A blank value
is the same as leaving the param out; any other malformed value — a non-numeric id, an unknown
status, a non-ISO or impossible date, `outstanding`/`overdue` other than `true`/`false`, a
`_from` after its `_to`, or an array (`status[]=`) — returns `400` with the param in `errors.source`:

```json
{
  "errors": {
    "status": 400,
    "title": "Invalid filter",
    "source": "due_from",
    "description": "due_from must be an ISO 8601 date (YYYY-MM-DD)"
  }
}
```

```bash
curl "https://connect.safariportal.dev/acc/{account_id}/invoices?file_id=42&overdue=true&limit=10" \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": [
    {
      "id": "9",
      "number": "INV-1007",
      "status": "partially_paid",
      "file_id": "42",
      "currency": "USD",
      "total_amount": 525000,
      "created_at": "2026-03-10T09:00:00.000Z",
      "updated_at": "2026-06-15T14:22:00.000Z"
    }
  ],
  "meta": {
    "total_count": 31,
    "total_pages": 4,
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

## Retrieve an invoice

```
GET /acc/{account_id}/invoices/{id}
```

Requires `financials:read`. Returns the invoice with its full payment detail, including
`amount_paid`, `balance_due`, and the `payments` array. Returns `404` if the invoice
does not exist, belongs to another account, or is not visible to the member.

```bash
curl https://connect.safariportal.dev/acc/{account_id}/invoices/9 \
  -H "Authorization: Bearer <access_token>"
```

**Response `200`**

```json
{
  "data": {
    "id": "9",
    "number": "INV-1007",
    "status": "partially_paid",
    "file_id": "42",
    "currency": "USD",
    "total_amount": 525000,
    "created_at": "2026-03-10T09:00:00.000Z",
    "updated_at": "2026-06-15T14:22:00.000Z",
    "primary_contact_id": "101",
    "amount_paid": 262500,
    "balance_due": 262500,
    "payments": [
      {
        "id": "55",
        "direction": "receivable",
        "amount": 262500,
        "currency": "USD",
        "status": "paid",
        "due_date": "2026-04-01",
        "paid_at": "2026-03-28T11:05:00.000Z"
      },
      {
        "id": "56",
        "direction": "receivable",
        "amount": 262500,
        "currency": "USD",
        "status": "planned",
        "due_date": "2026-07-01",
        "paid_at": null
      }
    ]
  }
}
```

See [Errors](README.md#errors) and [Pagination](README.md#pagination) in the README for
shared conventions.
