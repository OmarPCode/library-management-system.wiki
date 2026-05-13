# Componentes y Diagrama de Clases

## Componentes Principales

| Componente | Descripción |
|---|---|
| **Usuario** | Gestión de usuarios del sistema con roles |
| **Libro** | Catálogo de libros con disponibilidad |
| **Categoría** | Clasificación temática de libros |
| **Préstamo** | Control de préstamos y devoluciones |

## Diagrama de Clases

```mermaid
classDiagram
    class Usuario {
        +int id
        +string name
        +string email
        +string password
        +string role
        +DateTime created_at
        +createUser()
        +getUsers()
        +getUserById()
        +updateUser()
        +deleteUser()
    }

    class Libro {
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

    class Categoria {
        +int id
        +string name
        +string description
        +getCategories()
        +getCategoryById()
        +createCategory()
        +updateCategory()
        +deleteCategory()
    }

    class Prestamo {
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

    Usuario "1" --> "0..*" Prestamo : realiza
    Libro "1" --> "0..*" Prestamo : es parte de
    Categoria "1" --> "0..*" Libro : clasifica
```

## Roles de Usuario

### Administrador
- Registrar, editar y eliminar libros
- Registrar y editar categorías
- Administrar usuarios
- Consultar todos los préstamos
- Registrar devoluciones

### Usuario Lector
- Iniciar sesión
- Consultar catálogo
- Ver disponibilidad
- Registrar préstamo
- Consultar su historial
