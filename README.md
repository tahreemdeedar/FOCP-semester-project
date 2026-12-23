# Cold Chain Management System

A modular, 12-part C++ console application built to manage vaccine cold-chain operations—including role-based authentication, 17-character batch code decoding, dynamic inventory tracking, fridge temperature monitoring, and persistent file storage.

Built as a **Fundamentals of Computer Programming (FOCP)** semester project at **(BSCS, Fall 2026)**.

---

## Key Features

* **Role-Based Access Control (RBAC):** Supports Admin (`A`), Storekeeper (`S`), and Viewer (`V`) roles with Caesar `+3` password encoding, password strength validation, and failed login attempt tracking.
* **Batch Code Decoder & Validator:** Trims whitespace, normalizes input to uppercase, validates format and ranges, and verifies a modulo-26 check character.
* **Dynamic Inventory Management:** Add, edit, and delete vaccine batches stored in dynamic arrays with flat-file persistence (`inventory.txt`).
* **Cold-Chain Temperature Monitoring:** Uses 2D arrays (`[Fridges][Time Slots]`) to store and analyze temperature readings across fridges `F1`–`F6` and detect excursions.
* **Audit Logging & Monthly Controls:** Tracks system actions for accountability/undo and prevents duplicate monthly runs for the same `YYMM` period.

---

## Architecture

This project uses a **Unity Build** architecture: `main.cpp` defines shared constants and `#include`s all 12 module `.cpp` files directly. This keeps the codebase cleanly modularized by responsibility while allowing single-command compilation without complex linker configurations.

```text
cold-chain-system/
├── main.cpp           # Entry point, shared constants, menu routing, and module includes
├── module01.cpp       # Authentication & User Management (users.txt)
├── module02.cpp       # Batch Code Cleaner, Validator & Decoder
├── module03.cpp       # Inventory Management (Add / Edit / Delete, inventory.txt)
├── module04.cpp       # [Add Module 04 title]
├── module05.cpp       # Fridge & Vaccine Operations (F1–F6, V01–V05)
├── module06.cpp       # [Add Module 06 title]
├── module07.cpp       # BHU / Distribution & Fridge Mapping
├── module08.cpp       # Monthly Processing (YYMM duplicate-run protection)
├── module09.cpp       # [Add Module 09 title]
├── module10.cpp       # Monthly Reporting / Expiry Tracking (YYMM)
├── module11.cpp       # Audit Log & Undo System
└── module12.cpp       # [Add Module 12 title]
