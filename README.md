# 📚 Library Management System

A comprehensive desktop application for library management, built with **Java 17**, **Java Swing (FlatLaf)**, and **MySQL**. The system supports full CRUD operations for books, readers, borrow/return workflows, staff management, and account authentication — all powered by a custom-built IoC container and AOP-based transaction management.

> **Course Project** — Posts and Telecommunications Institute of Technology (PTIT)

---

## ✨ Features

### 📖 Core Modules
- **Book Management** — CRUD operations with cover image upload, search by ID/title, and pagination
- **Reader Management** — Manage reader profiles with contact information and borrowing history
- **Borrow Card Management** — Full borrow/return workflow with state machine (Borrowing → Returned / Overdue → Punished)
- **Author, Category, Publisher, Shelf Management** — CRUD with many-to-many relationship support

### 👥 Staff & Authentication
- **Role-Based Access Control (RBAC)** — Admin and Staff roles with permission-guarded features
- **Secure Authentication** — BCrypt password hashing, login/logout, session management
- **Account Management** — Change username, change password with group-based validation

### 🗑️ Recycle Bin
- **Soft Delete** across all entity types with logical `is_deleted` flag
- **Restore or Permanently Delete** records from the recycle bin

### 📧 Notifications
- **Email Service** via Jakarta Mail (SMTP/Gmail) for overdue reminders and punishment notifications

---

## 🏗️ Architecture

The project follows a **Layered Architecture** with strict separation of concerns:

```
┌──────────────────────────────────────────────────────┐
│                   Presentation Layer                 │
│         (Swing Panels + Controllers + Dialogs)       │
├──────────────────────────────────────────────────────┤
│                    Service Layer                     │
│    (Business Logic + Validation + @Transactional)    │
├──────────────────────────────────────────────────────┤
│                      DAO Layer                       │
│         (JDBC + PreparedStatement + SQL)             │
├──────────────────────────────────────────────────────┤
│                     Database                         │
│               (MySQL 8 — 12 tables)                  │
└──────────────────────────────────────────────────────┘
```

### Key Architectural Highlights

| Pattern | Implementation |
|---|---|
| **Custom IoC Container** | `ApplicationContext` manages all component registration and resolution — no Spring DI |
| **AOP Transaction Management** | `TransactionManager` uses Spring AOP `ProxyFactory` + `MethodInterceptor` to auto-wrap `@Transactional` service methods with commit/rollback |
| **Abstract Factory** | `DAOFactory`, `ServiceFactory`, `ViewFactory`, `ControllerFactory` for component creation |
| **MVC** | View panels (Swing `JPanel`) ↔ Controllers ↔ Services |
| **DAO + DTO** | Data Access Objects with manual JDBC + Data Transfer Objects for cross-layer data flow |
| **Singleton** | Database connection, user session |
| **Builder** | Lombok `@Builder` for DTO construction |
| **Composition Root** | `MainApplication.runApp()` manually wires the entire dependency graph |

---

## 🗄️ Database Schema

The MySQL database consists of **12 normalized tables** with foreign key constraints and junction tables for many-to-many relationships:

```
account ──── role
staff ────── account
reader
author
publisher
category
shelf
book ─────── publisher, shelf
book_author ─── book, author        (M:N)
category_book ── book, category     (M:N)
shelf_book ──── book, shelf         (M:N)
borrow_card ─── reader
book_borrow_card ── borrow_card, book (M:N)
```

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| **Language** | Java 17 |
| **GUI** | Java Swing + [FlatLaf](https://www.formdev.com/flatlaf/) (Modern Look & Feel) |
| **Database** | MySQL 8.x |
| **Data Access** | JDBC (MySQL Connector/J 8.0.33) |
| **AOP** | Spring AOP 6.2 (ProxyFactory for transaction proxies only) |
| **Validation** | Jakarta Bean Validation + Hibernate Validator 8.0 + Custom Validators |
| **Email** | Jakarta Mail 2.1 + Angus Mail (SMTP/Gmail) |
| **Build Tool** | Apache Maven |
| **Code Gen** | Lombok 1.18 |
| **Testing** | JUnit 5 (Jupiter) |
| **Password Security** | jBCrypt 0.4 |

---

## 📁 Project Structure

```
src/main/java/com/ptit/librarymanagement/
│
├── MainApplication.java              # Entry point & Composition Root
│
├── common/                            # Shared utilities
│   ├── authentication/Session.java    # Singleton session management
│   ├── dbutils/DbConnection.java      # Database connection (Singleton)
│   ├── enums/                         # BorrowState, Gender, Role
│   ├── mail/MailService.java          # Email service (SMTP)
│   ├── transactionmanager/            # @Transactional, TransactionManager (AOP)
│   ├── validation/                    # ValidationService, custom validators
│   └── Pageable.java                  # Pagination utility
│
├── context/                           # Custom IoC Container & Factories
│   ├── applicationcontext/            # ApplicationContext (DI container)
│   ├── controller/                    # ControllerFactory
│   ├── dao/                           # DAOFactory
│   ├── service/                       # ServiceFactory, TransactionManagerServiceFactory
│   └── view/                          # ViewFactory
│
├── dao/                               # Data Access Objects (JDBC)
│   ├── AccountDAO.java
│   ├── BookDAO.java
│   ├── BorrowCardDAO.java
│   └── ...                            # 9 DAO classes total
│
├── dto/                               # Data Transfer Objects
│   ├── BookDTO.java
│   ├── BorrowCardDTO.java
│   ├── AccountDTO.java
│   └── ...                            # 10 DTO classes total
│
├── service/                           # Business Logic Layer
│   ├── AccountService.java            # Auth, password hashing
│   ├── BookService.java
│   ├── BorrowCardService.java         # Borrow/Return/Punish workflow
│   └── ...                            # 9 service classes total
│
└── presentation/                      # UI Layer (Swing)
    ├── loginview/                     # Login screen & controller
    ├── mainview/                      # Main frame, sidebar menu
    └── viewpanel/                     # Feature panels & controllers
        ├── BookPanel.java
        ├── BorrowCardPanel.java
        ├── RecycleBinPanel.java
        ├── controller/                # Panel controllers (MVC)
        └── component/                 # Reusable UI components
```

---

## 🚀 Getting Started

### Prerequisites

- **Java 17** (JDK 17+)
- **MySQL 8.x**
- **Apache Maven 3.8+**

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/Library-Management.git
   cd Library-Management
   ```

2. **Create the database**
   ```bash
   mysql -u root -p < initdata.sql
   ```

3. **Configure database connection**

   Update the connection settings in `DbConnection.java`:
   ```java
   private static final String URL = "jdbc:mysql://localhost:3306/library_management";
   private static final String USER = "root";
   private static final String PASSWORD = "your_password";
   ```

4. **Build and run**
   ```bash
   mvn clean compile exec:java -Dexec.mainClass="com.ptit.librarymanagement.MainApplication"
   ```

### Default Accounts

| Username | Password | Role |
|---|---|---|
| `admin1` | *(BCrypt hashed)* | Admin |
| `tester01` | *(BCrypt hashed)* | Admin |

---

## 🧪 Testing

```bash
mvn test
```

Unit tests are written with **JUnit 5 (Jupiter)**.

---

## 📸 Screenshots

> *Login screen, main dashboard, book management panel, borrow card workflow, recycle bin, etc.*

*(Add your screenshots here)*

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is for educational purposes. All rights reserved.

---

<p align="center">
  Built with ❤️ at <strong>PTIT</strong> — Posts and Telecommunications Institute of Technology
</p>
