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
  "public_url": "https://travel.safariportal.app/invoices/eyJfcmFpbHMiOnsiZGF0YSI6WzksIiJdfX0--3f1c…",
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
  "public_url": "https://travel.safariportal.app/invoices/eyJfcmFpbHMiOnsiZGF0YSI6WzksIiJdfX0--3f1c…",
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

| Field               | Type              | Description                                                                                  |
| ------------------- | ----------------- | -------------------------------------------------------------------------------------------- |
| `id`                | string            | Unique identifier for the invoice                                                            |
| `number`            | string            | Human-readable invoice number (e.g. `"INV-1007"`)                                           |
| `status`            | string            | One of `draft`, `not_paid`, `partially_paid`, `paid_in_full`, `voided`                      |
| `file_id`           | string            | ID of the file (trip / tour request) this invoice belongs to — resolve via the [Files](files.md) endpoint |
| `currency`          | string            | ISO 4217 currency code (e.g. `"USD"`)                                                       |
| `total_amount`      | integer \| null   | Invoice total as billed, before refunds, in minor units (cents). May be `null` on a draft with no payments yet. |
| `public_url`        | string            | The page where the client views and pays the invoice. The link does not expire, so it can be stored and sent later. |
| `created_at`        | string (ISO 8601) | When the invoice was created                                                                 |
| `updated_at`        | string (ISO 8601) | When the invoice was last updated                                                            |

The following four fields are **only present on the retrieve (show) endpoint**:

| Field                | Type              | Description                                                                                                    |
| -------------------- | ----------------- | -------------------------------------------------------------------------------------------------------------- |
| `primary_contact_id` | string \| null    | ID of the primary customer contact — resolve via the [Contacts](contacts.md) endpoint                         |
| `amount_paid`        | integer           | Paid receivables less refunds already paid out, in minor units (cents). Negative if refunds exceed receipts.   |
| `balance_due`        | integer           | Outstanding balance in minor units (cents). Negative when an unpaid refund is owed to the client. Zero can also mean an unpaid receivable and an unpaid refund of the same size cancelling out, not only that nothing is outstanding.              |
| `payments`           | array             | The invoice's payments — see [Payment object](#payment-object) below                                          |

> **Arithmetic note.** Do not treat `amount_paid + balance_due = total_amount` as a
> closed identity. On discounted invoices, `amount_paid` is the raw paid total while
> `balance_due` is discount-aware, so the three values need not sum consistently.
> Refunds split the same way: one already paid out nets off `amount_paid`, one still
> owed nets off `balance_due`. Either field can go negative.

### Payment object

| Field       | Type                     | Description                                                              |
| ----------- | ------------------------ | ------------------------------------------------------------------------ |
| `id`        | string                   | Unique identifier for the payment                                        |
| `direction` | string                   | `receivable` (incoming payment) or `refund` (outgoing refund)            |
| `amount`    | integer                  | Amount billed, in minor units (cents) of `currency`                      |
| `currency`  | string                   | ISO 4217 currency code                                                   |
| `amount_gross` | integer \| null | Settled amount before processing fees, in minor units of `settlement_currency`. `null` until the payment settles. |
| `fees`        | integer \| null          | Processing fees taken from the settled amount, in minor units of `settlement_currency`. `0` when none were charged, `null` until the payment settles. |
| `amount_net`  | integer \| null          | Settled amount after fees (`amount_gross` less `fees`), in minor units of `settlement_currency`. `null` until the payment settles. |
| `settlement_currency` | string \| null  | ISO 4217 code the payment settled in. It can differ from `currency` when the processor converted the payment. `null` until the payment settles. |
| `status`    | string                   | One of `planned`, `pending`, `paid`, `failed`, `voided`                 |
| `due_date`  | string (ISO date) \| null| Due date in `YYYY-MM-DD` format, or `null` if not set                   |
| `paid_at`   | string (ISO 8601) \| null| When the payment was marked paid, or `null` if not yet paid              |

## Scopes

| Scope              | Endpoints  |
| ------------------ | ---------- |
| `financials:read`  | List, Get  |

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

## Webhooks

An invoice sends an `invoice.created` [webhook](webhooks.md) event once it can be shared,
which means its payment methods are set, or the account is exempt from that requirement. A
Safari Portal Payments invoice is announced only once the account activates Safari Portal
Payments. Authorization invoices are not in this API, so they send no event. It needs
`financials:read`. Later edits send nothing. See
[When "created" fires](webhooks.md#when-created-fires).

## Endpoints

| Method | Path                               | Scope              | Description          |
| ------ | ---------------------------------- | ------------------ | -------------------- |
| `GET`  | `/acc/{account_id}/invoices`       | `financials:read`  | List invoices        |
| `GET`  | `/acc/{account_id}/invoices/{id}`   | `financials:read`  | Retrieve an invoice  |

## List invoices

```
GET /acc/{account_id}/invoices
```

Requires `financials:read`. Returns the invoices visible to the member, ordered newest
first (by `created_at` descending, then `id` descending). Returns invoice fields only —
payments are not included in the list response. Supports
[pagination](README.md#pagination) via `page` and `limit`.

| Query param   | Description |
| ------------- | ----------- |
| `page`        | Page number (default `1`) |
| `limit`       | Items per page (default `25`, maximum `100`) |
| `file_id`     | Only invoices on this file |
| `status`      | Comma-separated statuses, matching any of them: `draft`, `not_paid`, `partially_paid`, `paid_in_full`, `voided` |
| `contact_id`  | Only invoices whose primary customer (`primary_contact_id`) is this contact |
| `outstanding` | `true`: only invoices with money still to move — at least one `planned` or `pending` payment, due date or not |
| `overdue`     | `true`: only invoices with a `planned` or `pending` payment past its due date |
| `due_from`    | ISO date (`YYYY-MM-DD`): only invoices with a `planned` or `pending` payment due on or after it |
| `due_to`      | ISO date: only invoices with a `planned` or `pending` payment due on or before it |
| `paid_from`   | ISO date: only invoices with a `paid` payment paid on or after it |
| `paid_to`     | ISO date: only invoices with a `paid` payment paid on or before it |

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
