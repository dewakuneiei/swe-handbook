# Database Design Principles: Clean Structure and Long-Term Maintenance

## 1. Main Principle

Design tables around **business entities and their relationships**. Do not design the database only to reduce the number of tables.

A database with more tables can be easier to maintain when each table has a clear purpose. However, adding tables without a real reason can make the system harder to understand.

The goal is not to have the fewest tables or the most tables. The goal is to have a clear structure that matches the business rules.

## 2. Separate Data with Different Responsibilities

Use separate tables when the data represents different business concepts, has a different lifecycle, or needs different rules.

For example:

- `users` stores account information.
- `user_activity_logs` stores actions performed by users.

These tables have different responsibilities. Account details may be updated, while activity logs are usually added over time and may have different access, retention, and performance requirements.

Do not split every group of columns into a new table, though. A table should represent a meaningful entity or relationship, not just a collection of fields.

## 3. Understand Foreign Keys and NULL Values

A nullable foreign key is not automatically a bad design. It is correct when the relationship is optional in the business rules.

For example, an order may have an optional `coupon_id` because a customer can place an order without using a coupon.

However, be careful when one table contains many optional foreign keys for different product types:

```text
payments
- id
- user_id
- course_id       NULL
- subscription_id NULL
- ebook_id        NULL
- amount
- status
```

This design can become difficult to maintain as new product types are added. It may also allow unclear or invalid combinations, such as a payment linked to more than one product type.

Before adding a nullable foreign key, ask:

- Is this relationship really optional?
- What does `NULL` mean in this business process?
- Could this relationship belong to another entity, such as an order?

## 4. Recommended Structure for an E-commerce Flow

For a system that sells courses or other products, a useful design is to separate **Orders**, **Order Items**, and **Payments**.

### Example tables

| Table | Responsibility | Example columns |
|---|---|---|
| `users` | Stores user account information | `id`, `name`, `email` |
| `user_activity_logs` | Stores user actions and history | `id`, `user_id`, `activity_type`, `created_at` |
| `products` | Stores products available for sale | `id`, `name`, `current_price`, `product_type` |
| `orders` | Stores one checkout or purchase request | `id`, `user_id`, `status`, `total_amount`, `created_at` |
| `order_items` | Stores each product included in an order | `id`, `order_id`, `product_id`, `quantity`, `unit_price` |
| `payments` | Stores payment attempts and results for an order | `id`, `order_id`, `provider`, `amount`, `status`, `paid_at` |

If the system only sells courses, use a `courses` table instead of creating a general `products` table too early. A general product model is useful when the business really needs to sell different types of products.

### Relationship overview

```mermaid
erDiagram
    USERS ||--o{ USER_ACTIVITY_LOGS : has
    USERS ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : appears_in
    ORDERS ||--o{ PAYMENTS : has
```

The relationships mean:

- One user can place many orders.
- One order contains one or more order items.
- One product can appear in many order items.
- One order can have no payment yet, or have multiple payment attempts.
- One user can have many activity log records.

### Why separate Orders from Payments?

An **order** describes what the customer wants to buy. A **payment** describes how the customer pays for that order and what happens during the payment process.

They are different business concepts and may have different lifecycles.

For example:

1. A customer creates an order with two courses.
2. The order has two rows in `order_items`.
3. The customer tries to pay, but the payment fails.
4. The customer tries again, and the next payment succeeds.

The order stays the same, while the system can store both payment attempts. The order status and payment status can also be managed separately.

### Why use `order_items`?

`order_items` connects orders and products. It also stores details about each purchased item, such as quantity and the price at the time of purchase.

Keep the purchase-time price in `order_items.unit_price`. Do not rely only on the current price in `products`, because a product's price may change later. The old order should still show the price the customer agreed to pay.

## 5. Why Not Connect Payments Directly to Courses?

A simple design may put `course_id` directly in `payments`:

```text
payments
- id
- user_id
- course_id
- amount
- status
```

This can be acceptable when every payment always covers exactly one course and the business is expected to stay that simple.

However, it becomes limited when one checkout can include multiple courses or other products. A payment is usually for the whole order, not for one specific course.

In the order-based design:

- `payments.order_id` points to `orders.id`.
- `order_items.order_id` points to `orders.id`.
- `order_items.product_id` points to `products.id`.

This lets one payment cover an order with multiple items, without making the payment table depend directly on every product type.

A separate table such as `course_product_payments` is not needed for this common order flow. Use a junction table when the business relationship is truly many-to-many and there is no better business entity, such as an order, to represent it. When the relationship has its own data, give the table a name that explains its role, such as `order_items` or `enrollments`.

## 6. A Practical Decision Checklist

Before creating, combining, or separating tables, ask these questions:

1. **Is this a separate business concept?** If it has its own meaning, rules, or lifecycle, it may deserve its own table.
2. **Is this a one-to-many relationship?** Put the foreign key on the many side in most cases.
3. **Is this a many-to-many relationship?** Use a junction table. Give it a meaningful name if it stores relationship details.
4. **Is the relationship optional?** Allow `NULL` only when the business rules say the relationship can be missing.
5. **Must old records keep their original values?** Store the required historical values, such as the purchase-time price in `order_items`.
6. **Am I adding this table for a real reason?** Avoid extra tables that only move columns around without adding a clear concept or rule.

## 7. Final Guidelines

- Prefer clear responsibilities over a low table count.
- Model real business entities and relationships.
- Keep account data, activity history, orders, order items, and payments separate when they have different purposes.
- Use foreign keys to protect relationships between records.
- Use nullable foreign keys only when the relationship is optional by design.
- Use junction tables for real many-to-many relationships.
- Keep historical values when later changes must not change old transactions.
- Avoid overengineering. Start with the business rules you have today, and add abstractions when the system needs them.

**Remember:** A maintainable database is not the database with the fewest tables. It is the database whose structure is easy to understand, protects data correctly, and can change with the business without unnecessary redesign.
