# Components and Class Diagram

## Main components

| Component | Description |
|---|---|
| **User** | Library users, each with a role |
| **Book** | Book catalog with availability |
| **Category** | Subject classification for books |
| **Loan** | Loan and return tracking |

## Class diagram

```mermaid
classDiagram
    class User {
        +int id
        +string name
        +string email
        +string role
        +DateTime created_at
        +getUsers()
        +createUser()
    }

    class Book {
        +int id
        +string title
        +string author
        +string isbn
        +int year
        +int available
        +int category_id
        +DateTime created_at
        +getBooks()
        +getBookById()
        +getAvailableBooks()
        +createBook()
        +updateBook()
        +deleteBook()
    }

    class Category {
        +int id
        +string name
        +string description
        +getCategories()
        +getCategoryById()
        +createCategory()
        +updateCategory()
        +deleteCategory()
    }

    class Loan {
        +int id
        +int user_id
        +int book_id
        +DateTime loan_date
        +DateTime return_date
        +string status
        +createLoan()
        +getLoans()
        +getLoansByUser()
        +returnLoan()
    }

    User "1" --> "0..*" Loan : borrows
    Book "1" --> "0..*" Loan : is part of
    Category "1" --> "0..*" Book : classifies
```

## Loan rules

- A book can only be lent if it is available. Creating a loan marks the book as unavailable.
- Returning a loan sets its status to `returned`, stores the return date and marks the book as available again.
- A loan that was already returned cannot be returned again.

## User roles (planned)

Users are stored with a role (`reader` by default). Login and role-based permissions are planned but not implemented yet.

### Administrator
- Create, edit and delete books
- Create and edit categories
- Manage users
- See all loans
- Register returns

### Reader
- Sign in
- Browse the catalog
- Check availability
- Borrow a book
- See their loan history
