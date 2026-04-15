# Express Banking System (Node.js + JavaScript)

A production-style banking system that demonstrates core **Data Structures and Algorithms** with a practical API layer.

## Implemented Data Structures

1. Linked List (Linear)
- `Node` and `LinkedList` are custom-built.
- Used for:
  - Sequential storage of all accounts (`accountsList`)
  - Per-account transaction history (`transactionHistory`)

2. Binary Search Tree (Non-linear)
- `TreeNode` and `BST` are custom-built.
- Used for efficient account lookup by account number.

## Why LinkedList + BST Hybrid

- **LinkedList** gives straightforward insertion-order traversal and simple append for transaction logs.
- **BST** gives faster account search compared to scanning a list.
- Combined design balances traversal use-cases and search performance.

## Time Complexity

- Account creation:
  - BST duplicate check + insert: `O(h)` (expected `O(log n)`, worst `O(n)`)
  - LinkedList append: `O(1)`
- Balance check: `O(h)` via BST
- Transfer:
  - Two BST lookups: `O(h)` + `O(h)`
  - Balance updates and transaction appends: `O(1)`
  - Total: `O(h)`
- Account traversal:
  - LinkedList traversal: `O(n)`
  - BST in-order traversal: `O(n)`

> `h` = height of BST, `n` = number of accounts.

## Project Structure

```text
/banking-system
│── /models
│   ├── Node.js
│   ├── LinkedList.js
│   ├── TreeNode.js
│   ├── BST.js
│   └── Bank.js
│── /services
│   └── bankingService.js
│── /routes
│   └── bankRoutes.js
│── /utils
│   └── validators.js
│── /tests
│   └── banking.test.js
│── index.js
│── package.json
│── README.md
```

## API Endpoints

Base URL: `http://localhost:3000/api/bank`

UI URL: `http://localhost:3000/app`

Dedicated UI Pages:
- `http://localhost:3000/app/create-account`
- `http://localhost:3000/app/balance`
- `http://localhost:3000/app/transfer`
- `http://localhost:3000/app/accounts`

1. Create account
- `POST /create-account`
- Body:
```json
{ "accountNumber": 1001, "initialBalance": 500 }
```

2. Check balance
- `GET /balance/:id`

3. Transfer funds
- `POST /transfer`
- Body:
```json
{ "fromAccount": 1001, "toAccount": 1002, "amount": 200 }
```

4. Get account details
- `GET /accounts/:id`

5. List all accounts
- `GET /accounts`

## Validation and Security Controls

- Positive-integer account number validation
- Positive amount validation
- Minimum opening balance enforcement
- Duplicate account prevention
- Sufficient balance checks
- Prevent self-transfer
- Error-safe flow that validates all transfer conditions before mutation

## Run Locally

```bash
cd banking-system
npm install
npm start
```

## Run Tests

```bash
npm test
```

## Example Usage (cURL)

```bash
curl -X POST http://localhost:3000/api/bank/create-account \
  -H "Content-Type: application/json" \
  -d '{"accountNumber":1001,"initialBalance":1000}'

curl http://localhost:3000/api/bank/balance/1001

curl -X POST http://localhost:3000/api/bank/transfer \
  -H "Content-Type: application/json" \
  -d '{"fromAccount":1001,"toAccount":1002,"amount":250}'
```
