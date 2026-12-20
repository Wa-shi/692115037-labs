# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | Watcharachai Leatsuriyakarn |
| **Nickname** | Washi |
| **Student ID** | 692115037 |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/shop` | 200, the shop |
| `GET /api/menu` | 200, all 9 menu items |
| `GET /api/menu?category=drink` | 200, only the items in that category |
| `GET /api/menu/F01` | 200, one item · unknown id → 404 `{ error }` |
| `POST /api/orders` `{ "itemId": "D01", "qty": 2 }` | 201, the new order · unknown itemId or bad qty → 400 `{ error }` |
| `GET /api/orders` | 200, all saved orders |
| `DELETE /api/orders/1` | 204, no body · unknown id → 404 `{ error }` |
| any other `/api/...` | 404 `{ error: "No route GET /api/pizza" }` |

## Screenshot

![My Kad Café order page](screenshot.png)

## What I learned today

404 means the address does not exist, for example a menu id that is not on the menu. 400 means the address is right but the data I sent is wrong, for example qty 0 or an itemId that does not exist. My orders are gone after a restart because they are kept in an array in memory, not in a database.

## AI-use statement

I used Claude (AI) in this lab. It gave me the fixes for the five warm-up bugs and example code for Tasks 1–8 in app.js, and explained each line in Thai. It also helped me debug why Task 8 failed (my DELETE route was below the 404 handler) and wrote a draft of this README. I typed the code into my files, ran npm run warmup and npm test with myself for anathor knowlage i lerned form KONGRAKSYAM in you tube for understude some therory of this work like node js ,for now i just can explain harf of each route but i will try for better soon.
