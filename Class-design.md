# Class Design

The system uses multiple classes to represent different entities in the library.

---

## User Class (Base Class)

| Attribute | Description |
|----------|-------------|
| username | Unique identifier |
| password | User password |
| fullName | Name of user |

Methods:

- getUsername()
- getPassword()
- getFullName()
- getRole()

---

## Member Class

Derived from the User class.

| Attribute | Description |
|----------|-------------|
| borrowedBookIds | List of borrowed books |

Methods:

- borrowBook()
- returnBook()
- hasBorrowedBook()

---

## Admin Class

Derived from User.

| Method | Description |
|-------|-------------|
| getRole() | Returns admin role |

---

## Library Class

Handles the main system logic.

| Method | Description |
|-------|-------------|
| borrowBook() | Borrow a book |
| returnBook() | Return a book |
| reserveBook() | Add reservation |
| getOverdueBooks() | Detect overdue books |
| generateSystemReport() | Generate reports |

---

## ConsoleUI Class

Handles user interaction.

| Method | Description |
|-------|-------------|
| run() | Starts program |
| memberMenu() | Member operations |
| adminMenu() | Administrator operations |