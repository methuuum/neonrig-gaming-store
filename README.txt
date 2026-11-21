NEONRIG — MIAMI LIQUID GLASS GAMING STORE PROTOTYPE
====================================================

HOW TO TEST IN CHROME
1. Extract the ZIP.
2. Double-click index.html (or right-click > Open with > Google Chrome).
3. Keep index.html, style.css and app.js in the same folder.
4. Keep an internet connection for externally hosted photos and Google Fonts.

WHAT WORKS LOCALLY
- Responsive storefront / shop / category filters / search / sorting.
- Product cards, wishlist hearts, cart and quantity controls.
- Custom PC Builder with sample components, live LKR totals.
- Initial compatibility checks: CPU socket, motherboard RAM type, form factor,
  graphics card length, rough PSU headroom; other checks need human review.
- Demo checkout creates demo orders in your browser's localStorage.
- Order history, order details, clipboard sharing, status edits in Admin Demo.
- Product add/edit/delete and order export in Admin Demo.
- Dark/light mode stored in localStorage.

IMPORTANT: THIS IS A FRONT-END PROTOTYPE, NOT A PRODUCTION E-COMMERCE SERVICE.
- It DOES NOT process payments or submit orders to a real store.
- No real authentication, database, stock synchronization, or secure admin panel.
- Product names, prices, specifications and availability are examples only.
- Images are loaded from third-party websites; image links can break and their
  rights/licenses must be verified before publishing commercially.
- Browser localStorage stores data locally and is NOT secure storage for
  real customer personal information. Use fake details for testing.
- For actual launch, implement a secure server/API, payment gateway with
  signature verification, server-side prices, stock transactions, production
  compatibility validation, customer privacy/security, HTTPS and policies.

FILES: index.html / style.css / app.js

V4 UPDATES
- Click a Builder component's selector to see visual options with thumbnails.
- Current chosen part's thumbnail appears inside its selector and in the right-side build summary.
- Admin Demo is now a top navigation item (also in mobile menu/footer).
- Admin Demo > Builder Parts & Photos lets you edit individual builder part photo URLs and prices.
- Use HTTPS product photo URLs that you have permission to display; the default photos
  are illustrative category photos and are NOT verified exact-SKU product images.
- All admin changes remain local browser demo data. No password or secure login exists.

V5: Image-selection dropdown opens within its card, without overlapping adjacent options. Admin Demo access is available through footer only.

V6: Three-step demo checkout: customer details, delivery/pickup with requested date, payment preference for delivery or demo pickup confirmation. This is not a real payment gateway or real booking.

V7 GAMING LOUNGE
- Homepage lounge promotion and new top/mobile navigation tab.
- Demo private gaming lounge at Rs. 1,000/hour with date, duration, time-slot and game selection.
- Customer booking form and browser-local simulated availability (one room), stored locally.
- Admin Demo in footer > Lounge bookings: see and change local booking statuses, export JSON.
- No live availability, merchant notification, online payment or real booking; a secure
  multi-user backend and verified licensing for publicly offered games are required.

V8: Gaming lounge booking requests now include a Rs. 500 advance payment reference field, pending verification status, and remaining balance summary. Game illustrations load from official storefront image URLs where available (network required); storefront art rights and commercial game licenses must be checked before launch. No bank details, actual payment processing, or real booking confirmation provided.

V9: About Us + Contact Us are available in desktop/mobile navigation; contact enquiry form copies a message only (does not send). Set actual address, phone, email, and hours before launch.

V10 MANAGEMENT DASHBOARD
- Footer > Admin Demo opens a management login page.
- DEMO ONLY: username 1234, password 1234.
- Dashboard cards, products & stock, orders, builder photo pricing, lounge bookings, employees, settings.
- Employee management: add, edit, delete and export JSON. Records stored in this browser's localStorage.
- All login checks run entirely in JavaScript. They are NOT secure, and are not a real authentication system.
- Do not enter real employee, payroll, banking, or customer data. For public deployment, install a secure backend and authenticated admin roles.


V11 POINT OF SALE
- Admin Demo -> Login 1234 / 1234 -> Point of Sale. Click products, adjust quantities, enter customer / discount / payment, then complete sale and print an 80mm-oriented demo receipt.
- Sales & Bills shows history and printable receipts. Browser localStorage is the only persistence.
- Customer Orders -> Bill in POS loads a web order and prevents re-billing it. On completion, the order is marked Completed and catalogue product inventory is reduced. Custom PC builds are treated as a single line: actual component stock is NOT decremented and MUST be reconciled manually.
- Local orders/sales/products are visible across tabs in the SAME browser origin/profile, with storage event refresh. They are NOT real-time cross-device/cloud synced.
- Real shared web/POS operation requires authenticated server APIs and transactional database stock deduction, order lifecycle, payment processing, backup, audit trail. Do not publish admin with 1234 password; no live payments are processed.
