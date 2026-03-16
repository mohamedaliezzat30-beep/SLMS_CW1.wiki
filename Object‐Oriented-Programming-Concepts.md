# Object-Oriented Programming Concepts

The Smart Library Management System demonstrates key OOP principles.

---

## Inheritance

Inheritance is implemented using the User base class.

Structure:

User
 ├── Member
 └── Admin

Both Member and Admin inherit common attributes from the User class.

---

## Encapsulation

Encapsulation ensures that each class manages its own internal data.

For example:

The Library class controls all borrowing rules. Other classes cannot directly modify book status.

---

## Polymorphism

Polymorphism allows different classes to implement the same function differently.

Example:

getRole()

Member → returns "Member"

Admin → returns "Admin"