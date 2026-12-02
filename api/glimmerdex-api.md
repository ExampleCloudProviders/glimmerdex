# Glimmerdex API reference

**Glimmerdex, Inc.** · Version 1.12 · Updated 22 October 2026

REST API for semantic search, hybrid search, reranking and hosted vector indexes. Accounts, projects, API keys and billing are managed only in the Glimmerdex console.

The Glimmerdex API is the product: create indexes, upsert and delete documents, run semantic, hybrid or keyword queries and rerank results. Every call is made on behalf of one project and authenticated with that project's API key.

The API has no endpoints for sign-up, accounts, projects, orders, subscriptions, invoices or usage. These are managed by the account owner in the console at `https://console.glimmerdex.example`. See Accounts and billing.

| Region | Base URL |
| --- | --- |
| US West (Oregon) | `https://api.glimmerdex.example/v1` |
| EU Central (Frankfurt) | `https://eu.api.glimmerdex.example/v1` |

## Contents

1. Getting started
2. Authentication
3. Indexes
4. Documents
5. Query
6. Rerank
7. Rate limits
8. SDKs
9. Accounts and billing

## 1. Getting started

_Regions, conventions, a first request and errors._

### Your first request

1. Sign up at `https://console.glimmerdex.example/signup` and create a project. Each project lives in one region.
2. Copy the project's API key from **Project settings → API keys**.
3. Create an index, upsert a few documents and run a query, as shown below.

```bash
curl https://api.glimmerdex.example/v1/indexes/help-center/query \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "How do I reset my password?", "mode": "hybrid", "top_k": 5}'
```

### Conventions

- Requests and responses are JSON, UTF-8. Timestamps are ISO 8601 in UTC.
- Use the base URL of the region where the project was created; a key is rejected in the other region.
- Index names are 3 to 45 characters: lowercase letters, digits and hyphens.
- Document IDs are strings of up to 512 characters chosen by you; upserting an existing ID replaces the document.
- Lists are paginated with `limit` (max 100) and `cursor`.

### Errors

Errors use HTTP status codes and a JSON body with a machine-readable `code`.

```json
{
  "error": {
    "code": "dimension_mismatch",
    "message": "Vector has 768 dimensions; index help-center expects 1024.",
    "param": "documents[3].vector"
  }
}
```

| Status | Meaning |
| --- | --- |
| 400 | Invalid request; see `code` and `param` |
| 401 | Missing, invalid or revoked API key |
| 402 | Free tier allowance used up or spending limit reached; add a card or raise the limit in the console |
| 403 | The key is read-only, or belongs to another project or region |
| 404 | Index or document not found |
| 409 | Conflict, for example an index name already in use |
| 413 | Request body over 10 MB |
| 429 | Rate limit exceeded; see Rate limits |
| 500, 503 | Temporary error; retry with exponential backoff |

## 2. Authentication

_Project API keys, permissions and rotation._

Every request carries a project API key in the `Authorization` header as a Bearer token. API keys are created, rotated and revoked only in the console (**Project settings → API keys**); there is no API to create keys and no OAuth flow.

```http
GET /v1/indexes HTTP/1.1
Host: api.glimmerdex.example
Authorization: Bearer YOUR_API_KEY
```

| Key permission | Allows |
| --- | --- |
| `read` | Query, rerank, list and describe indexes, fetch documents |
| `read_write` | Everything in `read`, plus create and delete indexes, upsert and delete documents |

- A project can have up to 20 active keys. Keys never expire; rotate them by creating a new key and revoking the old one.
- Keys are shown once, when created. Store them in a secret manager and never in client-side code.
- Every key belongs to exactly one project, and all usage made with a key is counted on that project.

### Check an API key

`GET /whoami`

Returns the project and permission of the key used. It does not return account, plan or billing details.

**Example response**

```json
{
  "project_id": "prj_5c1e9a",
  "project_name": "help-center-prod",
  "region": "us-west",
  "key_id": "key_8f20",
  "key_name": "backend",
  "permission": "read_write"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 401 | invalid_api_key | The key is unknown or revoked |

## 3. Indexes

_Create, list, describe and delete serverless indexes._

An index holds documents with their vectors, text and metadata. Indexes are serverless: you choose the dimension and metric, and Glimmerdex manages capacity. With `embedding.model` set, Glimmerdex embeds text for you; otherwise you send vectors.

### Create an index

`POST /indexes`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| name | string | yes | Index name, unique in the project |
| dimension | integer | conditional | Vector dimension, 2 to 4,096; required without `embedding` |
| metric | string | no | `cosine` (default), `dotproduct` or `euclidean` |
| embedding | object | no | `model`: `gdx-embed-2` to embed text automatically; `field`: the text field to embed |
| hybrid | boolean | no | Build a keyword index for hybrid and keyword queries; default `true` |
| metadata_schema | object | no | Field names and types to index for filtering |

**Example request**

```json
{
  "name": "help-center",
  "metric": "cosine",
  "embedding": {
    "model": "gdx-embed-2",
    "field": "text"
  },
  "hybrid": true,
  "metadata_schema": {
    "product": "string",
    "language": "string",
    "updated_at": "datetime"
  }
}
```

**Example response**

```json
{
  "name": "help-center",
  "dimension": 1024,
  "metric": "cosine",
  "embedding": {
    "model": "gdx-embed-2",
    "field": "text"
  },
  "hybrid": true,
  "status": "initializing",
  "host": "help-center-prj5c1e9a.svc.glimmerdex.example",
  "created_at": "2026-10-14T08:21:40Z"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | index_exists | An index with this name exists in the project |
| 403 | index_limit_reached | The plan's index limit is reached |

### List indexes

`GET /indexes`

**Example response**

```json
{
  "data": [
    {
      "name": "help-center",
      "status": "ready",
      "dimension": 1024,
      "metric": "cosine",
      "hybrid": true
    }
  ],
  "next_cursor": null
}
```

### Describe an index

`GET /indexes/{name}`

Returns the configuration and statistics of the index. `status` is `initializing`, `ready`, `restoring` or `deleting`.

**Example response**

```json
{
  "name": "help-center",
  "status": "ready",
  "dimension": 1024,
  "metric": "cosine",
  "hybrid": true,
  "stats": {
    "document_count": 184220,
    "vector_count": 184220,
    "namespaces": {
      "default": 151004,
      "archive": 33216
    },
    "index_size_gb": 0.83
  }
}
```

### Delete an index

`DELETE /indexes/{name}`

Deletes the index and its documents. Deleted indexes can be restored from the console for 7 days.

**Example response**

```json
{
  "name": "help-center",
  "status": "deleting"
}
```

## 4. Documents

_Upsert, fetch and delete documents._

A document has an `id`, text or a vector, and optional metadata. Upserts are applied in order per document ID and are searchable within one second.

### Upsert documents

`POST /indexes/{name}/documents`

Inserts or replaces up to 500 documents per request (10 MB maximum). Send `text` when the index embeds for you, or `vector` otherwise.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| documents | array | yes | Documents: `id`, `text` or `vector`, `metadata` |
| namespace | string | no | Namespace; default `default` |

**Example request**

```json
{
  "namespace": "default",
  "documents": [
    {
      "id": "kb-1042#3",
      "text": "To reset your password, open Settings, choose Security and select Reset password.",
      "metadata": {
        "product": "app",
        "language": "en",
        "updated_at": "2026-09-30T12:00:00Z"
      }
    },
    {
      "id": "kb-1042#4",
      "text": "If you no longer have access to your email, contact your workspace administrator.",
      "metadata": {
        "product": "app",
        "language": "en",
        "updated_at": "2026-09-30T12:00:00Z"
      }
    }
  ]
}
```

**Example response**

```json
{
  "upserted": 2,
  "namespace": "default"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 400 | dimension_mismatch | A vector has the wrong dimension |
| 400 | too_many_documents | More than 500 documents in one request |

### Fetch a document

`GET /indexes/{name}/documents/{id}`

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| namespace | query | string | no | Namespace |
| include_vector | query | boolean | no | Return the vector; default `false` |

**Example response**

```json
{
  "id": "kb-1042#3",
  "text": "To reset your password, open Settings, choose Security and select Reset password.",
  "metadata": {
    "product": "app",
    "language": "en",
    "updated_at": "2026-09-30T12:00:00Z"
  }
}
```

### Delete a document

`DELETE /indexes/{name}/documents/{id}`

**Example response**

```json
{
  "deleted": 1
}
```

### Delete documents in bulk

`POST /indexes/{name}/documents/delete`

Deletes up to 1,000 documents by ID, or every document matching a metadata filter.

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| ids | array | no | Document IDs |
| filter | object | no | Metadata filter (see Query) |
| namespace | string | no | Namespace |

**Example request**

```json
{
  "filter": {
    "product": {
      "$eq": "legacy-app"
    }
  }
}
```

**Example response**

```json
{
  "deleted": 2318
}
```

## 5. Query

_Semantic, hybrid and keyword search with filters and built-in rerank._

One endpoint runs every search mode. Each call counts as one search query; with `rerank` it also counts as one rerank call.

| Mode | Ranks by |
| --- | --- |
| `semantic` | Vector similarity to the query embedding or `vector` |
| `hybrid` | Fusion of vector similarity and BM25 keyword score, weighted by `alpha` |
| `keyword` | BM25 keyword score only |

### Query an index

`POST /indexes/{name}/query`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| query | string | conditional | Query text; required unless `vector` is given |
| vector | array | conditional | Query vector, for indexes without managed embeddings |
| mode | string | no | `semantic` (default), `hybrid` or `keyword` |
| alpha | number | no | Hybrid weight from 0 (keyword) to 1 (semantic); default 0.6 |
| top_k | integer | no | Results to return, 1 to 1,000; default 10 |
| filter | object | no | Metadata filter with `$eq`, `$ne`, `$in`, `$nin`, `$gt`, `$gte`, `$lt`, `$lte`, `$and`, `$or` |
| namespace | string | no | Namespace; default `default` |
| rerank | object | no | `model` (`gdx-rerank-3`) and `top_n`: rerank the results before returning them |
| include_metadata | boolean | no | Default `true` |

**Example request**

```json
{
  "query": "How do I reset my password?",
  "mode": "hybrid",
  "alpha": 0.6,
  "top_k": 50,
  "filter": {
    "$and": [
      {
        "product": {
          "$eq": "app"
        }
      },
      {
        "language": {
          "$in": [
            "en",
            "de"
          ]
        }
      }
    ]
  },
  "rerank": {
    "model": "gdx-rerank-3",
    "top_n": 3
  }
}
```

**Example response**

```json
{
  "results": [
    {
      "id": "kb-1042#3",
      "score": 0.942,
      "text": "To reset your password, open Settings, choose Security and select Reset password.",
      "metadata": {
        "product": "app",
        "language": "en"
      }
    },
    {
      "id": "kb-1042#4",
      "score": 0.611,
      "text": "If you no longer have access to your email, contact your workspace administrator.",
      "metadata": {
        "product": "app",
        "language": "en"
      }
    },
    {
      "id": "kb-0877#1",
      "score": 0.203,
      "text": "Passwords must be at least 12 characters long.",
      "metadata": {
        "product": "app",
        "language": "en"
      }
    }
  ],
  "namespace": "default",
  "took_ms": 48
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 400 | invalid_filter | The filter references an unindexed field or uses an unknown operator |
| 400 | hybrid_not_enabled | The index was created with `hybrid: false` |

## 6. Rerank

_Rerank any list of candidate texts against a query._

Use the standalone endpoint to rerank results from another search engine. Each call counts as one rerank call per 100 documents (rounded up).

### Rerank documents

`POST /rerank`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| query | string | yes | The query |
| documents | array | yes | Up to 1,000 strings, or objects with `id` and `text` |
| model | string | no | `gdx-rerank-3` (default) or `gdx-rerank-3-lite` |
| top_n | integer | no | Results to return; default all |
| return_documents | boolean | no | Include the text in results; default `false` |

**Example request**

```json
{
  "query": "warranty for refurbished laptops",
  "model": "gdx-rerank-3",
  "top_n": 2,
  "documents": [
    {
      "id": "p-118",
      "text": "All refurbished laptops include a 12-month warranty."
    },
    {
      "id": "p-204",
      "text": "New laptops ship with a 24-month warranty."
    },
    {
      "id": "p-311",
      "text": "Refurbished phones are covered for 6 months."
    }
  ]
}
```

**Example response**

```json
{
  "results": [
    {
      "id": "p-118",
      "index": 0,
      "relevance_score": 0.971
    },
    {
      "id": "p-204",
      "index": 1,
      "relevance_score": 0.334
    }
  ],
  "model": "gdx-rerank-3",
  "took_ms": 37
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 400 | too_many_documents | More than 1,000 documents |
| 400 | document_too_long | A document is longer than 4,096 tokens |

## 7. Rate limits

_Request limits per project and the headers that report them._

Limits apply per project and per operation type. When a limit is exceeded the API returns `429` with a `Retry-After` header in seconds.

| Operation | Free | Pay as you go | Enterprise |
| --- | --- | --- | --- |
| Query | 10 per second | 200 per second | Custom |
| Rerank | 5 per second | 100 per second | Custom |
| Upsert and delete | 5 requests per second | 50 requests per second | Custom |
| Index management | 10 per minute | 60 per minute | 60 per minute |

| Header | Meaning |
| --- | --- |
| `X-RateLimit-Limit` | Requests allowed in the current window |
| `X-RateLimit-Remaining` | Requests left in the window |
| `X-RateLimit-Reset` | Seconds until the window resets |
| `Retry-After` | Seconds to wait after a `429` |

> **Note:** Higher limits are available on Enterprise plans. Contact sales@glimmerdex.example.

## 8. SDKs

_Official Python and JavaScript clients._

The official SDKs wrap every endpoint, retry `429` and `5xx` responses with backoff and read the key from the `GLIMMERDEX_API_KEY` environment variable when none is passed.

### Python

```bash
pip install glimmerdex
```

```python
from glimmerdex import Glimmerdex

client = Glimmerdex(api_key="YOUR_API_KEY", region="us-west")
index = client.index("help-center")

index.upsert([
    {"id": "kb-1042#3", "text": "To reset your password, open Settings...", "metadata": {"product": "app"}},
])

results = index.query(
    "How do I reset my password?",
    mode="hybrid",
    top_k=50,
    rerank={"model": "gdx-rerank-3", "top_n": 3},
)
for hit in results:
    print(hit.id, hit.score)
```

### JavaScript and TypeScript

```bash
npm install @glimmerdex/client
```

```javascript
import { Glimmerdex } from "@glimmerdex/client";

const client = new Glimmerdex({ apiKey: "YOUR_API_KEY", region: "eu-central" });

const { results } = await client.rerank({
  query: "warranty for refurbished laptops",
  documents: ["All refurbished laptops include a 12-month warranty.", "New laptops ship with a 24-month warranty."],
  topN: 1,
});
console.log(results[0].relevanceScore);
```

| SDK | Package | Minimum runtime |
| --- | --- | --- |
| Python | `glimmerdex` | Python 3.9 |
| JavaScript / TypeScript | `@glimmerdex/client` | Node.js 18, modern browsers (server-side keys only) |

## 9. Accounts and billing

_Accounts, projects, usage and invoices are managed in the console only. There is no billing or usage API._

The Glimmerdex API covers search and retrieval only. Everything about accounts and money is handled in the console at `https://console.glimmerdex.example` by the account owner and the members they invite. **The console is the only place to manage billing.**

| Task | Where | API |
| --- | --- | --- |
| Sign up and create an account | Console sign-up page, by the organisation that will use the service | None |
| Create projects, invite members | Console | None |
| Create, rotate and revoke API keys | Console, Project settings | None |
| Choose or change plan, add a card | Console, Billing | None |
| See usage | Console, Usage: daily charts of queries, rerank calls and index storage per project for your own account | None |
| Set a spending limit | Console, Billing | None |
| Download invoices | Console, Billing: PDF invoices | None |

### How you are billed

- Usage is billed monthly on actual usage: search queries per 1,000, rerank calls per 1,000 and index storage per GB-month, with the first 10,000 search queries each month free.
- On the first day of each month the card of the account owner is charged for the previous month, and a PDF invoice is emailed to the account owner and the billing contacts.
- Each account has one card and receives one invoice covering all its projects. Invoices cannot be split per project or addressed to a third party.

### What is not available

- There is no billing or usage API: no endpoints for accounts, orders, subscriptions, plans, invoices, usage or charges.
- There is no usage export and no billing file. Usage is shown only as charts in the console for the account's own projects.
- There is no multi-account or parent-child account structure: one organisation, one account.
- There is no reseller program and no partner pricing. Glimmerdex is sold directly; customers sign up online and are invoiced by Glimmerdex.

> **Note:** If you are interested in reselling Glimmerdex, contact partners@glimmerdex.example. We do not currently have a reseller program.

---

© 2026 Glimmerdex, Inc.. Developer support: support@glimmerdex.example. Status: status.glimmerdex.example.
