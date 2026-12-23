# Restaurant — Offline Software

100% offline. Double-click `index.html` to run in any browser. No internet needed.
Data is saved in that browser (localStorage, key `restaurantDB_v1`) — take regular backups from **Settings & Backup**.

## Default logins
- Admin: `admin` / `admin123` (full access)
- Manager: `manager` / `manager123` (everything except Settings)
- Cashier: `cashier` / `cashier123` (Dashboard, POS, Tables, Reservations, Kitchen, Orders, Menu, Customers)

Change passwords in Settings after first login.

## Modules
- Dashboard: today sales/orders/expenses/profit, khata due, low stock, tables occupied, today's reservations, 7-day sales
- POS Billing: menu categories + search, dine-in/takeaway/delivery, table select, waiter select, discount, tax %, paid/change/khata, **split bill per person**, printable receipt + kitchen slip, WhatsApp-ready receipt text
- Tables & Waiters: 8 tables seeded (Free/Occupied/Reserved), add/delete tables, waiters with orders served + sales per waiter
- Reservations: customer, phone, date/time, guests, table, advance, Arrived/Cancelled status (updates table status)
- Kitchen List: today's orders with table/waiter, reprint kitchen slip
- Menu: 21 sample items (BBQ, Karahi, Rice, Chinese, Desi, Breads, Starters, Desserts, Drinks), add/edit/delete, stock
- Customers / Khata: balances, receive payment
- Stock: adjust, low-stock alerts
- Purchases & Suppliers: payable balances, optional stock-in
- Expenses, Staff (attendance + salary)
- Reports: date range sales/expenses/purchases/profit, item-wise sales, CSV export, print/PDF
- Settings: business name/address/phone/tax/footer, user management, backup download, restore, reset

Currency: PKR. Dine-in order automatically marks its table Occupied.

## Premium UI (v2)
Catchy premium dynamic redesign: bold hero login + dashboard, 3D tilt cards, parallax gradient shapes, glassmorphism, animated counters, SVG bar/donut charts, smooth page transitions. Same data key and logins as v1 — old data works.
