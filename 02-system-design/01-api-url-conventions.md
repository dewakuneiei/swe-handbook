# API & URL Conventions — Beginner vs Pro

> This file = **"How to write URLs the right way."**
> Looking for **techniques** (URL remembers the modal, ID design, pagination)? Go to [`02-url-design-patterns.md`](./02-url-design-patterns.md)

---

## The Idea in One Picture

A URL is like a **home address**.

- **Path** = which house → `/users/123`
- **Query** = how you want to see it (sort, page, filter) → `?sort=name&page=2`
- **HTTP Method** = what you do there (GET = look, POST = create, DELETE = remove)

The method is already the verb. So the **URL does not need a verb**.

---

## Cheat Table

| # | Topic | ❌ Beginner | ✅ Pro |
|---|---|---|---|
| 1 | Noun-based | `GET /getAllUsers` | `GET /users` |
| 2 | Plural | `GET /user/123` | `GET /users/123` |
| 3 | Nesting | `/users/1/orders/2/items/3/reviews/4` | `/users/1/orders/2` then flatten |
| 4 | Kebab-case | `/shippingAddresses` | `/shipping-addresses` |
| 5 | Action | `POST /cancelOrder?id=123` | `POST /orders/123/cancel` |
| 6 | Path vs Query | `GET /products?id=123` | `GET /products/123` |
| 7 | Versioning | `GET /users` (no version) | `GET /api/v1/users` |

---

## 1. Use Nouns, Not Verbs

**Rule:** An endpoint is a *thing* (a resource). Never a verb. The HTTP method is the verb.

**Why:** No confusion. Anyone can read the URL and understand it. Every backend dev expects this.

❌ Anti-pattern

```http
GET  /getAllUsers
POST /createNewOrder
GET  /fetchProductById?id=123
```

✅ Best Practice

```http
GET  /users
POST /orders
GET  /products/123
```

> 🌍 **Real example:** GitHub REST API uses `GET /repos/{owner}/{repo}/issues`. There is no `/getIssues` anywhere.

---

## 2. Always Use Plural

**Rule:** A collection is always plural. It does not matter what you do to it.

**Why:** One rule for the whole API. You never have to guess singular or plural.

❌ Anti-pattern

```http
GET  /user/123
POST /order
GET  /product
```

✅ Best Practice

```http
GET  /users/123
POST /orders
GET  /products
```

> 🌍 **Real example:** Stripe uses `/v1/customers`, `/v1/charges`, `/v1/subscriptions`. All plural.

---

## 3. Keep Nesting to 2–3 Levels

**Rule:** You can put a resource under its parent when one clearly owns the other. But stop at 2 or 3 levels.

**Why:** The URL shows the relationship. You do not need to open the docs.

❌ Anti-pattern

```http
GET /users/123/orders/45/items/7/reviews/9/comments/2
```

✅ Best Practice

```http
GET /users/123/orders          # all orders of user 123
GET /users/123/orders/45       # order 45 of user 123
GET /comments/2                # once a resource has its own id, flatten it
```

> 🌍 **Real example:** GitHub uses `GET /repos/{owner}/{repo}/issues/{issue_number}/comments`. But when you already have a comment id, you go straight to `/repos/{owner}/{repo}/issues/comments/{comment_id}` instead of nesting deeper.

---

## 4. Use Kebab-case

**Rule:** When a path has more than one word, join the words with `-`. Not camelCase. Not `_`.

**Why:** It is safe in a URL, easy to read, and browsers and search engines handle it best.

❌ Anti-pattern

```http
GET /shippingAddresses
GET /shipping_addresses
```

✅ Best Practice

```http
GET /shipping-addresses
GET /user-profiles/123/payment-methods
```

> 🌍 **Real example:** Stripe uses `/v1/payment-intents`, `/v1/setup-intents`, `/v1/tax-rates`.

---

## 5. Non-CRUD Actions Become Sub-resources

**Rule:** Some jobs are not create, read, update, or delete. Things like cancel, resend, or approve. Do not put the verb at the front. Make the action a sub-resource instead.

**Why:** Your API stays RESTful, even when the business logic is more than CRUD.

❌ Anti-pattern

```http
POST /cancelOrder?id=123
GET  /resendInvoiceEmail?orderId=123
```

✅ Best Practice

```http
POST /orders/123/cancel
POST /invoices/123/resend
POST /users/123/reset-password
```

> 🌍 **Real example:** Stripe uses `POST /v1/subscriptions/{id}/cancel`. GitHub uses `PUT /repos/{owner}/{repo}/issues/{issue_number}/lock`.

---

## 6. Path vs Query — Use the Right One

**Rule:**

- **Path** says *which one* (resource + id)
- **Query** filters, sorts, pages, or changes the view. **Never use it to name the main resource.**

**Why:** The URL keeps the right meaning. And it is much easier to cache in the browser or the CDN.

❌ Anti-pattern

```http
GET /products?id=123
```

✅ Best Practice

```http
GET /products/123
GET /products?category=shoes&sort=-price&page=2
```

> 🌍 **Real example:** GitHub Search API — `GET /search/issues?q=repo:facebook/react+is:open&sort=created&order=desc`.

---

## 7. Add a Version from Day One

The classic beginner mistake is **no version at all**. Later you need a breaking change, and every old client breaks at the same time.

You have two options. Pick one and use it everywhere.

### 7.1 URI Versioning (version in the path)

```http
GET /api/v1/users/123
GET /api/v2/users/123
```

- ✅ Clear. You can see it. Easy to test. Old clients keep working.
- ❌ The same resource now has more than one URL.

> 🌍 **Real example:** X/Twitter uses `api.twitter.com/2/tweets`. Stripe uses `api.stripe.com/v1/charges`.

### 7.2 Header Versioning (version in a header)

```http
GET /users/123
X-GitHub-Api-Version: 2022-11-28
```

- ✅ Clean URL. One resource has one URL forever.
- ❌ You cannot see the version in the URL. You cannot test it with a plain browser.

> 🌍 **Real example:** The GitHub REST API does versioning only through the `X-GitHub-Api-Version` header.

---

## ✅ Checklist Before You Merge a PR

- [ ] No verbs in the path (except sub-resource actions, see #5)
- [ ] Every resource is plural
- [ ] Nesting is 3 levels or less
- [ ] Multi-word paths use `-`, not `_` or camelCase
- [ ] The main resource id is in the path, not in the query
- [ ] The query is only for filter / sort / paginate / view state
- [ ] There is a version, and the whole API uses the same strategy

---

## 🎯 The One Rule That Matters Most

> **Be consistent.** Any choice is fine, but the whole system must match.
> An API that mixes `/users` with `/order`, or mixes `-` with `_`, is worse than an API that picks an "ugly" style and uses it everywhere.
