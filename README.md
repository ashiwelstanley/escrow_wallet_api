# escrow_wallet_api
A backend API implementing escrow-based transactions using a double-entry ledger system to ensure financial integrity and traceability.


# Escrow Wallet API

## Overview
The Escrow Wallet API is a backend system designed to simulate secure financial transactions using an escrow mechanism backed by a double-entry ledger model. The system ensures transactional integrity, traceability, and consistency across multi-party interactions.

This project demonstrates core backend engineering principles applicable to financial systems, including wallet management, escrow workflows, and structured transaction logging.

---

## Key Features

### Wallet Management
- Create and manage user wallets
- Support balance tracking and updates

### Double-Entry Ledger System
- Every transaction records both debit and credit entries
- Ensures financial consistency and auditability
- Prevents imbalance in transaction records

### Escrow Transaction Flow
- Buyer deposits funds into escrow
- Funds are held securely until transaction conditions are met
- Funds can be:
  - Released to vendor
  - Refunded to buyer

### Transaction State Management
- PENDING
- HELD (Escrow)
- RELEASED
- REFUNDED

### Transaction Logging
- All operations are recorded with timestamps
- Enables traceability and debugging

---

## Tech Stack

- **Backend:** Node.js, Express.js  
- **Database:** PostgreSQL  
- **ORM:** Prisma  

---

## System Design Concepts

This project applies key financial and backend engineering concepts:

- Double-entry accounting model for transaction integrity  
- Separation of concerns between wallets, transactions, and escrow logic  
- Event-driven transaction state transitions  
- Structured API design for extensibility  

---

## API Endpoints (Planned)

| Method | Endpoint              | Description                     |
|--------|----------------------|---------------------------------|
| POST   | /users/create        | Create a new user              |
| POST   | /wallet/deposit      | Deposit funds into wallet      |
| POST   | /escrow/create       | Create escrow transaction      |
| POST   | /escrow/release      | Release funds to recipient     |
| POST   | /escrow/refund       | Refund escrow to sender        |
| GET    | /transactions        | Retrieve transaction history   |

---

