# System Architecture

The Smart Library Management System follows a modular object-oriented architecture.

The architecture separates user interaction, system logic, and data management into different classes.

---

## Architecture Components

| Component | Description |
|----------|-------------|
| ConsoleUI | Manages menus and system interaction |
| Library | Handles borrowing and reservation logic |
| UserStore | Stores and authenticates users |
| Book | Represents library books |
| Member | Represents system users |
| Admin | Represents administrators |

---

## System Flow

1. Program starts in **main.cpp**
2. ConsoleUI displays the main menu
3. User selects an action
4. ConsoleUI calls the relevant function
5. Library processes book operations

---

## Architecture Diagram (Conceptual)

User → ConsoleUI → Library → Book Data

ConsoleUI communicates with:

- Library
- UserStore
- ActionStore

This separation improves maintainability and readability.