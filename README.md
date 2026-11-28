# AF POS — Clothing Shop Point of Sale

A complete point-of-sale web app by **AFAI Developer** — built for clothing/garment shops in Pakistan.

## What it does
- 16 clothing products with sizes (Shalwar Kameez, Shirts, Trousers & Jeans, Ladies Suits, Kids Wear, Winter) — search + category filters
- Live bill panel: quantities, percent/flat discounts
- Payment methods: Cash, Card, JazzCash, EasyPaisa, Udhaar
- Quick-cash buttons with automatic change calculation
- Thermal-style receipt with Download + Copy (for WhatsApp sharing)
- Today's Sales dashboard (revenue, bills, items sold, cash in drawer)
- Stock view: inventory stats, low-stock alerts, restock buttons, add-product form
- Hold / Resume bills

Note: demo data lives in the page session and resets when the page is closed.

## How to put it live (GitHub + Vercel)
1. Extract this zip. You will get a folder named `af-pos`.
2. On GitHub, create a new repository (e.g. `af-pos`) and open **Add file → Upload files**.
3. Drag the WHOLE `af-pos` folder into the upload box — do NOT open the folder and select the files inside, or the structure breaks.
4. Commit. Check the repo tree shows the `af-pos` folder with `index.html` inside.
5. On Vercel, **Add New → Project → Import** the repo. Set **Root Directory** to `af-pos`. No build settings needed (static site). Deploy.
6. Vercel will give you the live URL (e.g. https://af-pos.vercel.app).

## Links
- Portfolio: https://afaideveloper.com
- Built by AFAI Developer — WhatsApp +92 324 4452233
