# Fast Food Shop — Offline Software (v1)

Complete offline fast food shop management in ONE file: `index.html`.
No internet, no installation, no external libraries.

## How to run
Double-click `index.html` — it opens in Chrome/Edge/Firefox.

## Default logins (change in Settings after first login)
| Role | Username | Password | Access |
|---|---|---|---|
| Admin | admin | admin123 | Everything incl. settings, users, backup |
| Manager | manager | manager123 | Everything except settings/backup |
| Cashier | cashier | cashier123 | Dashboard, POS, orders, menu, customers |

## Modules
- **Dashboard** — today sales/orders/expenses/profit, khata due, low-stock alerts, last 7 days sales chart
- **POS Billing** — tap menu items, categories + search, dine-in/takeaway/delivery, table/rider note, customer select, discount, tax %, paid/change/khata due, save order, print receipt, print kitchen slip
- **Orders** — full order history, search, reprint receipt, WhatsApp-ready receipt text (copy)
- **Menu** — add/edit/delete items, categories, prices, stock (10 sample items included, edit freely)
- **Customers / Khata** — customer list, phone, udhaar balance, receive payment
- **Stock** — stock levels, low-stock warnings, adjust/set quantities (sales auto-reduce stock)
- **Purchases** — supplier, item, qty, cost, paid, payable balance; optional auto-add to menu stock
- **Expenses** — category, note, amount
- **Staff** — staff list, role, monthly salary, daily attendance marking
- **Reports** — date-range sales/orders/expenses/purchases/profit, item-wise sales, orders CSV export, print/PDF
- **Settings & Backup** — business name/address/phone/tax/receipt footer, user management + password change, one-click backup download, restore from backup file, reset

## Where is the data?
Saved in the browser's local storage on this computer (`localStorage`, key `fastFoodShopDB_v1`).
⚠️ If browser data/cache is cleared, data is lost — download a backup regularly from **Settings & Backup** and keep it safe. Restore brings everything back.

## Notes
- Currency: PKR (Rs). Receipt prints in narrow thermal style.
- Works on phone/tablet browser too (responsive), but data stays on that device/browser.

## Premium UI (v2)
Catchy premium dynamic redesign: bold hero login + dashboard, 3D tilt cards, parallax gradient shapes, glassmorphism, animated counters, SVG bar/donut charts, smooth page transitions. Same data key and logins as v1 — old data works.
