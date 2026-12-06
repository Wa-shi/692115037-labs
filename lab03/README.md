# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | Watcharachai Leatsuriyakarn (วัชรชัย เลิศสุริยกาญจน์) |
| **Nickname** | Washinpm |
| **Student ID** | 692115037 |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3001   (stop with Ctrl + C)   my computer uses port 3000 for Grafana, so I run it on port 3001
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

This is my page running with npm start.

![My Kad Café page](screenshot.png)

npm run slow shows Loading menu while it waits.

![Loading menu](screenshot-slow.png)

npm run broken shows the red error box.

![Error message](screenshot-broken.png)

npm run warmup passes all 5 bugs.

![Warm-up](screenshot-warmup.png)

npm test passes all 12 tests.

![Tests](screenshot-test.png)

## What I learned today

fetch needs await two times. The first await waits for the server to answer and gives me a Response, and the second await waits for res.json() to read the body and turn it into real data. While the page waits it shows Loading menu, and if the server sends an error like HTTP 500 it shows a red error box. The weather has its own try and catch, so if it fails the menu still works. may be this time EiEi ^^.

## AI-use statement

I used Claude (an AI tool) in this lab. It wrote example code and explained how each part works. I ran npm run warmup and npm test myself, checked the page in the browser with start, slow and broken, and read to understand the process then i will get advice with P'TA for next class. 
