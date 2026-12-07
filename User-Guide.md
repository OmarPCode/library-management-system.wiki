# User Guide

This page explains how to use the application from the browser.

- **Production:** https://biblioteca-frontend-prod.pages.dev
- **Development:** https://biblioteca-frontend-dev.pages.dev

The navigation bar at the top has four sections: **Books**, **Loans**, **Categories** and **Users**. The app opens on **Books**.

> There is no sign-in yet, so every section is available to anyone who opens the app. See [Components](Components) for the planned roles.

## Typical workflow

1. Create the **categories** you need.
2. Add the **books** and assign each one a category.
3. Register the library **users**.
4. Lend a book to a user from **Loans**.
5. When the user brings the book back, register the **return**.

## Categories

Categories group books by subject (for example *Computer Science* or *Literature*).

- **Add a category:** type a **Name** (required) and an optional **Description**, then click **Add**.
- **Delete a category:** click **Delete** next to it and confirm.

## Books

The table lists every book with its **Title**, **Author**, **Category** and whether it is **Available**.

- **Add a book:** click **+ Add book**, fill in **Title** and **Author** (required), and optionally **ISBN**, **Year** and **Category**. Click **Save**. New books are available by default.
- **Delete a book:** click **Delete** in the **Actions** column and confirm.

A book shows **Available: No** while it is on loan.

## Users

The table lists every user with their **Name**, **Email** and **Role**.

- **Add a user:** click **+ Add user**, fill in **Full name** and **Email** (both required), choose a role (**Reader** or **Administrator**) and click **Save**.

## Loans

### Lend a book

1. Choose a **User**.
2. Choose an **Available book**. Only books that are not on loan appear in this list.
3. Click **Create loan**.

The book is marked as unavailable and the loan appears in the table with the status **Active**.

### Register a return

Click **Return** next to an active loan. The loan changes to **Returned**, the return date is saved and the book becomes available again.

### Loans table

| Column | Meaning |
|---|---|
| User | Who borrowed the book |
| Book | The borrowed book |
| Date | When the loan was created |
| Status | **Active** (still borrowed) or **Returned** |
| Actions | **Return** button for active loans |

## Error messages

| Message | Cause |
|---|---|
| `Book not available` | The book is already on loan |
| `Book not found` | The book does not exist or was deleted |
| `Loan not found or already returned` | The loan was already returned |
| `Name and email are required` | A user was created without a name or email |

## Using the API directly

Every action in the app calls the REST API, so you can also use it with tools like `curl` or Postman. The full list of endpoints is in the [README](https://github.com/OmarPCode/library-management-system#api). Example:

```bash
# List available books
curl https://biblioteca-backend-prod.omar-3b9.workers.dev/api/books/available

# Lend book 1 to user 2
curl -X POST https://biblioteca-backend-prod.omar-3b9.workers.dev/api/loans \
  -H "Content-Type: application/json" \
  -d '{"userId": 2, "bookId": 1}'

# Return loan 5
curl -X PUT https://biblioteca-backend-prod.omar-3b9.workers.dev/api/loans/5/return
```
