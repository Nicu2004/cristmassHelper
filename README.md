# 🎄 Christmas Helper

A multi-user C++ console application for managing Santa's gift lists. The system has two roles — **Admin** and **Elf** — each with their own menu and capabilities. User data and gift assignments are persisted to plain text files.

---

## 📋 Table of Contents

- [About the Project](#about-the-project)
- [Roles & Features](#roles--features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Setup & Installation](#setup--installation)
- [Running the App](#running-the-app)
- [Data Files](#data-files)
- [Project Structure](#project-structure)
- [Contributing](#contributing)

---

## About the Project

Christmas Helper is a C++ terminal application built around OOP concepts — inheritance, polymorphism, and linked list data structures. It allows multiple elves to log in and manage their assigned children's gift lists, while an admin account oversees all users and generates global reports.

Passwords are encrypted using an XOR cipher before being stored in `users.txt`.

---

## Roles & Features

### 🔑 Admin
- Create new Elf accounts (password is XOR-encrypted on save)
- Change an existing Elf's password
- Disable an Elf's account
- View global reports — all children across all Elves, with total gifts and prices

### 🧝 Elf
- Assign gifts (toys and sweets) to children
- List all children with their assigned gifts
- View individual child details
- View individual gift details
- Remove a gift from a child
- View a personal report (gift count + total price per child)

All Elf data (children and gifts) is loaded from `gifts.txt` on login and saved back on logout.

---

## Tech Stack

| Technology | Purpose |
|---|---|
| C++ (standard) | Core language |
| STL (`list`, `vector`, `tuple`, `fstream`) | Data structures & file I/O |
| XOR Cipher | Password encryption |
| Plain text files | Data persistence |

No external libraries or build system required — just a C++ compiler.

---

## Prerequisites

- A C++ compiler supporting **C++11 or later** (e.g. `g++`, `clang++`, MSVC)

---

## Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/Nicu2004/cristmassHelper.git
cd cristmassHelper
```

### 2. Compile

```bash
g++ main.cpp -o ChristmasHelper
```

> Make sure all `.h` header files are in the same directory as `main.cpp`.

---

## Running the App

```bash
./ChristmasHelper        # Linux / macOS
ChristmasHelper.exe      # Windows
```

On startup, the app prompts for a username and password. Credentials are loaded from `users.txt`. The app then routes to either the Admin or Elf menu based on the logged-in user's role.

**Default login flow:**
1. Enter your username
2. Enter your password
3. Admin accounts see the Admin menu; active Elf accounts see the Elf menu; inactive accounts are rejected

---

## Data Files

The app reads and writes two plain text files in the project root:

### `users.txt`
Stores all user accounts, one per line:

```
<name> <xor-encrypted-password> <isAdmin (0/1)> <isActive (0/1)>
```

Example:
```
admin abc123 1 1
elfAlice xyz789 0 1
```

### `gifts.txt`
Stores each elf's children and their assigned gifts, one record per line:

```
<elfName> <kidName> <toy1> <toy1price> <sweet1> <sweet1price> ...
```

Example:
```
elfAlice Maria Ball 12.5 Chocolate 3.0
elfAlice Ion Lego 45.0 Candy 2.5
```

Toys and sweets alternate in pairs. Both files are auto-updated when the session ends.

---

## Project Structure

```
cristmassHelper/
├── main.cpp            # Entry point — login, routing, admin & elf session logic
├── User.h              # Base User class (name, password, status, activity)
├── Elf.h               # Elf class (extends User, holds Kid linked list)
├── Kid.h               # Kid struct/class with linked list of Gifts
├── Gift.h              # Gift class holding toys & sweets as tuples
├── giftActions.h       # Gift operations (assign, list, display, remove)
├── kidAction.h         # Kid management operations
├── diplayMenu.h        # Menu display functions (adminMenu, elfMenu)
├── xorCipher.h         # XOR password encryption/decryption
├── users.txt           # Persistent user data
├── gifts.txt           # Persistent gift & child assignment data
├── LICENSE             # MIT License
└── README.md
```

---

## Contributing

Suggestions are welcome!

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

> 🎅 Happy Holidays!
