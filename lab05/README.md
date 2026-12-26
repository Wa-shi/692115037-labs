# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | Watcharachai |
| **Nickname** | Washi |
| **Student ID** | _692115037_ |
| **Section** | 701 |

## How to run

```bash
cd lab05
npm install      # once, after git clone: downloads Express and EJS into node_modules
npm test         # Tasks 1–6
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My pages

| Address | Template | Data it gets |
|---|---|---|
| `/` | `home.ejs` | `title`, `shop` |
| `/menu` | `menu.ejs` | `title`, `items` |
| `/menu/:id` | `item.ejs` | `title`, `item` |
| `/about` | `about.ejs` | `title`, `shop` |
| any other address | `404.ejs` | `title` |

## Screenshot

_Take a screenshot of your /menu page: save it as `screenshot.png` in lab05 and it shows here._

![My Kad Café menu page](screenshot.png)

![My Kad Café home page](screenshot2.png)

## What I learned today

| Tag | What it does | In my work |
|---|---|---|
| `<% %>` | Runs code and shows nothing on the page | Loops over the menu and checks if an item is sold out, in `menu.ejs` |
| `<%= %>` | Shows a value and turns any HTML in it into plain text, so it is safe | `<%= shop.branch %>` in `about.ejs` |
| `<%- %>` | Puts raw HTML into the page without changing it, so I only use it with include | `<%- include("partials/head") %>` |

We use partials because every page has the same header and footer, so we write them only once. When I added the About link, I changed only header.ejs and it showed on every page.

## AI-use statement

Same with in anather work , to explan what the diffenrent part of code done . what ,when, why, for, to understude. 