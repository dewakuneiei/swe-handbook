# URL Design Patterns & Techniques

> This file = **techniques you choose by situation** (not right or wrong — trade-offs).
> Looking for the **basic naming rules** (noun, plural, kebab-case, path vs query)? Go to [`01-api-url-conventions.md`](./01-api-url-conventions.md)

---

## Contents

- [🔍 Quick Name Lookup — "what is this thing called?"](#-quick-name-lookup)
- [1. URL as State — the modal survives a refresh](#1-url-as-state)
  - [1.1 Query Param State Sync — the easy way](#11-query-param-state-sync-the-easy-way)
  - [1.2 Background Location — a modal on top of the old page](#12-background-location-pattern)
  - [1.3 Parallel / Intercepting Routes](#13-parallel--intercepting-routes)
  - [1.4 Shareable URL](#14-shareable--bookmarkable-url)
- [2. ID Design](#2-id-design-in-urls)
- [3. Pagination](#3-pagination)

---

# 🔍 Quick Name Lookup

Do you remember the feature but not the name? Start here. Copy the search words and go find a tutorial.

## The modal that survives a refresh

| I want | Real name | Search for this |
|---|---|---|
| The big idea | **URL as State** | `url as state` / `url as source of truth` |
| The easy way | **Query Param State Sync** | `sync state with url query params react` |
| Modal on top of the old page | **Background Location** | `react router modal background location` |
| The Next.js way | **Intercepting Routes** (+ **Parallel Routes**) | `next.js intercepting routes modal` |
| A link that opens an inner state | **Deep linking** | `deep linking web app` |

Other words people use for the same thing: *URL-driven UI*, *modal routes*, *route-based modal*, *state in the URL*.
In React Router the real variable is called `state.backgroundLocation`. In Next.js the folder is called `@modal`.

**If you only remember one word, remember `URL as State`.** The other three are just ways to build it.

## Everything else in this file

| I want | Real name | Search for this |
|---|---|---|
| Short id + nice title in the URL | **Hybrid ID (id + slug)** | `id and slug in url seo` |
| `cus_123` style ids | **Prefixed ID** | `prefixed resource ids api stripe` |
| Random unguessable id | **UUID / opaque ID** | `uuid vs sequential id api security` |
| Guessing other people's ids | **IDOR / enumeration attack** | `idor enumeration attack rest api` |
| Infinite scroll paging | **Cursor-based pagination** | `cursor based pagination api` |
| Page 1, 2, 3 paging | **Offset-based pagination** | `offset pagination limit offset` |
| Filters that stay after a refresh | **Bookmarkable / shareable URL** | `shareable url filter state` |

---

# 1. URL as State

## Core Idea: "The URL Is the Source of Truth"

Anything that must **survive a refresh**, or **look the same when you copy the link to a friend**, or **work with the back and forward buttons** — must live **in the URL**. Not only in component state.

**The beginner problem:**

```js
const [isModalOpen, setIsModalOpen] = useState(false)  // ❌ refresh, and it is gone
```

**The correct flow:**

```
1. user clicks an item   → the URL changes to ?modal=detail&id=123
2. user refreshes        → the browser loads the page again with the same URL
3. the page reads the URL → it finds modal=detail and id=123
4. the page opens the modal → then it fetches the data for id 123
5. result                → everything looks the same as before the refresh ✅
```

The key idea: **the modal is not open because someone clicked. It is open because the URL says so.**
The click only changes the URL. After that, the UI just draws whatever the URL describes.

---

## 1.1 Query Param State Sync (the easy way)

> 🔍 **Also called:** state in the URL, search params as state · **Search:** `sync state with url query params react` · **Key API:** `useSearchParams`

**Rule:** Keep small UI state in the query string. Which modal is open, which filters are on, which tab is active.

**Why:** It is fast to build. You do not need to change your routing. Great for modals, filters, and tabs.

```http
/products?modal=detail&productId=123
/dashboard?tab=billing
/watch?v=dQw4w9WgXcQ&t=120s
```

**Example (React + Next.js App Router):**

```jsx
'use client'
import { useRouter, useSearchParams, usePathname } from 'next/navigation'

export default function ProductList({ products }) {
  const router = useRouter()
  const pathname = usePathname()
  const params = useSearchParams()

  // 1) the UI reads the URL — not useState
  const openId = params.get('productId')

  // 2) "open the modal" really means "change the URL"
  const open = (id) => router.push(`${pathname}?modal=detail&productId=${id}`)
  const close = () => router.push(pathname)

  return (
    <>
      {products.map(p => <button key={p.id} onClick={() => open(p.id)}>{p.name}</button>)}

      {/* after a refresh openId is still there, so the modal opens by itself */}
      {openId && <ProductModal id={openId} onClose={close} />}
    </>
  )
}
```

> Inside `<ProductModal id={...}>` you then fetch the data for that id (useEffect, react-query, or a server component — all fine).

> 🌍 **Real example:** YouTube keeps the play position in `?t=`. Gmail keeps an open compose window in `?compose=new`.

---

## 1.2 Background Location Pattern

**Rule:** If the modal opens from a click inside the app, **remember the page the user was on**. Change the URL to the modal's route, but keep drawing the old page behind it. If the user opens that URL directly, or refreshes, show the **full page** instead — not a modal floating on an empty screen.

**Why:** You get smooth SPA feel (no full reload) and still get a URL that people can share and search engines can index.

```http
Click a photo on /feed          → the URL becomes /p/CqZ8x9j  (modal on top of /feed)
Open /p/CqZ8x9j directly/refresh → the full post page is shown
```

**How is this different from 1.1?**

| | 1.1 Query Param | 1.2 Background Location |
|---|---|---|
| URL | `/feed?post=123` | `/p/123` (a real route) |
| SEO | no | yes (it is a real page) |
| Difficulty | easy | medium |
| Good for | filters, tabs, in-app modals | content people share or search |

> 🌍 **Real example:** Instagram. Click a photo in the feed and `/p/{shortcode}/` opens as a modal over the feed. Open the same URL directly and you get the full post page.

---

## 1.3 Parallel / Intercepting Routes

**Rule:** Set up your routing so the framework can tell the difference between "the user clicked inside the app" (draw a modal) and "the user opened the URL or refreshed" (draw a full page). Modern frameworks support this directly.

**Why:** The user gets the view that matches how they arrived. Never an empty modal with nothing behind it.

```
app/
 ├─ feed/page.js
 ├─ @modal/(.)photo/[id]/page.js   ← intercepted: opened from /feed → a modal
 └─ photo/[id]/page.js             ← direct visit or refresh → a full page
```

In simple words: `photo/[id]/page.js` is the "real page". `@modal/(.)photo/[id]/page.js` is the "modal version of the same page". The framework picks the right one for you.

> 🌍 **Real example:** This is the Intercepting Routes feature of Next.js. Their docs point to Instagram's photo modal as the model for it.

---

## 1.4 Shareable / Bookmarkable URL

**Rule:** Every state that means something to the user should show up in the URL. Filters, page number, open modal, sort order.

**Why:** A copied link shows another person exactly the same thing. A refresh loses nothing. The browser back and forward buttons just work.

```http
/search?q=running+shoes&color=blue&size=42&sort=price-asc
```

> 🌍 **Real example:** Airbnb search. Every filter (dates, guests, price range, map area) is stored in the URL, so a shared link gives the same results.

---

# 2. ID Design in URLs

How do you choose? Ask two questions. **How sensitive is this data?** And **do you need SEO?**

| Type | Readable | Hard to guess | SEO | Good for |
|---|---|---|---|---|
| Sequential | ✅ | ❌ | ➖ | internal tools / admin |
| UUID | ❌ | ✅ | ❌ | sensitive data, distributed systems |
| Slug | ✅ | ✅ | ✅ | articles, public pages |
| Hybrid | ✅ | ➖ | ✅ | e-commerce products |
| Prefixed | ✅ | ✅ | ➖ | public APIs |

---

## 2.1 Sequential ID (auto-increment)

Use the counting number straight from the database (1, 2, 3, …).

- ✅ Easy to read. Fast to index and query.
- ❌ Easy to guess, so you get enumeration attacks (IDOR). It also leaks your business size. Order twice, one day apart, see the numbers jump by 500, and now a competitor knows your daily volume.

```http
GET /orders/1024
```

> 🌍 **Real example:** Early Twitter API v1 ids were simple counting numbers. That is one reason later versions moved to snowflake ids that nobody can guess.

---

## 2.2 UUID / Opaque ID

Use a random string with no structure, like a UUID v4.

- ✅ Nobody can guess it. Many machines can create ids at the same time without a collision.
- ❌ Long, impossible to read, and bad for SEO.

```http
GET /orders/f47ac10b-58cc-4372-a567-0e02b2c3d479
```

> 🌍 **Real example:** Firestore document ids and AWS ARNs use random ids for exactly this reason.

---

## 2.3 Slug

Turn the title into a clean string that people can read, and use it instead of a number.

- ✅ Readable and good for SEO.
- ❌ You must keep it unique yourself. And if the title changes later, the old link breaks.

```http
GET /articles/how-to-design-rest-apis
```

> 🌍 **Real example:** Medium — `medium.com/@username/how-to-design-rest-apis-3f9a2c1b4e8d`.

---

## 2.4 Hybrid (ID + Slug) ⭐

**Rule:** Put the id first. The database looks up that. Then add the slug after it, only to look nice and help SEO.

**Why:** Lookups stay fast because you use the id. The URL is still readable. And if the product name changes later, old links keep working, because the system only reads the id.

```http
GET /products/1024-blue-running-shoes-nike
```

> 🌍 **Real example:** Reddit permalinks — `reddit.com/r/programming/comments/1a2b3c/some_title_here/`. The system only needs `1a2b3c`. The rest is decoration, and the link works even if that part is wrong.

---

## 2.5 Prefixed ID ⭐

**Rule:** Put a short code in front of the id to say what kind of resource it is.

**Why:** You open a log and know at once what an id belongs to. And you get fewer bugs from sending the wrong kind of id to the wrong endpoint.

```http
GET /customers/cus_9s6XKzkNRiz8i3
GET /invoices/inv_4fA2xQmZ8Kp1
```

> 🌍 **Real example:** Stripe puts `cus_`, `ch_`, `sub_`, and `in_` in front of every object id on purpose.

---

# 3. Pagination

## 3.1 Offset-based

You say where to start and how many rows to take.

- ✅ Easy to understand. You can jump straight to any page (1, 2, … 50).
- ❌ It gets slower as the data grows, because the database must count past every skipped row. And if someone adds or deletes rows while you change pages, you will see items twice or miss them.

```http
GET /products?limit=20&offset=40
GET /products?page=3&per_page=20
```

> 🌍 **Real example:** GitHub REST list endpoints — `GET /repos/{owner}/{repo}/issues?page=2&per_page=30`.

---

## 3.2 Cursor-based ⭐

You use a cursor that points at the last item you loaded, and ask for "the next batch from here" instead of a fixed position.

- ✅ The speed stays the same no matter how big the data is. Nothing is repeated or skipped when the data changes while you scroll. This is the standard for infinite scroll.
- ❌ You cannot jump straight to page 50. You have to walk through the batches.

```http
GET /products?limit=20&cursor=eyJpZCI6MTA0MH0
```

> 🌍 **Real example:** Stripe — `GET /v1/customers?limit=10&starting_after=cus_9s6XKzkNRiz8i3`. X/Twitter API v2 uses `pagination_token` on the same idea.

**How to choose:** page numbers to click → offset. Scroll down and load more → cursor.

---

## 🎯 Cheat Sheet

| Principle | Takeaway |
|---|---|
| URL = State | Anything that must survive a refresh or be shared belongs in the URL, not only in memory |
| Modal + refresh | The modal opens because **the URL says so**, not because someone clicked |
| ID exposure | Whether a public id may be guessable depends on how sensitive the data is |
| Pagination | Page numbers = offset. Infinite scroll = cursor |
