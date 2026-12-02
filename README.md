<div align="center">

<a href="https://github.com/methuuum/neonrig-gaming-store">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=240&color=0:051428,45:168FF0,100:FF5AAE&text=NEONRIG&fontColor=FFFFFF&fontSize=76&fontAlignY=36&desc=BUILD%20BEYOND%20LIMITS&descAlignY=59&descSize=19&animation=fadeIn" alt="NEONRIG — Build Beyond Limits" width="100%" />
</a>

### 🎮 GAMING GEAR · CUSTOM PC BUILDS · PRIVATE LOUNGE · SMART RETAIL

<img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=22&duration=3000&pause=800&color=48CAFF&center=true&vCenter=true&width=700&lines=Your+dream+rig.+Your+rules.;Shopping+meets+next-gen+gaming.;Miami+blue+%C3%97+rose.+Built+for+gamers." alt="Animated NEONRIG tagline" />

<br />

![HTML5](https://img.shields.io/badge/HTML5-0B1630?style=for-the-badge&logo=html5&logoColor=FF6B9A)
![CSS3](https://img.shields.io/badge/CSS3-0B1630?style=for-the-badge&logo=css&logoColor=42C9FF)
![JavaScript](https://img.shields.io/badge/JavaScript-0B1630?style=for-the-badge&logo=javascript&logoColor=F7D75A)
![Responsive](https://img.shields.io/badge/Responsive-UI-42C9FF?style=for-the-badge&labelColor=0B1630)
![Prototype](https://img.shields.io/badge/Status-Frontend%20Prototype-FF65AA?style=for-the-badge&labelColor=0B1630)

<br />

[**Explore Features**](#-features) · [**Get Started**](#-quick-start) · [**Admin Demo**](#-admin-management-demo) · [**Roadmap**](#-roadmap)

</div>

---

## ✦ The NEONRIG Experience

**NEONRIG** is a modern gaming-focused storefront and management prototype, designed around a premium **Miami blue × rose** aesthetic. It combines hardware shopping, a customizable PC builder, private gaming lounge booking, and a browser-based management dashboard in one experience.

> **Build it. Play it. Own it.**  
> A concept built for the Sri Lankan gaming community. 🇱🇰

### ⚡ At a glance

| 🛒 Shopping | 🖥️ Custom builds | 🎮 Gaming lounge | 🧾 Management |
|:--|:--|:--|:--|
| Browse PCs and accessories | Select components and see a live estimated total | Choose game, date, time and duration | POS demo, receipts and product stock |
| Search and filter by category | Starter compatibility warnings | Rs. 1,000/hour example rate | Orders, staff and booking overview |
| Cart and multi-step demo checkout | Save/copy a build quote | Rs. 500 advance *request* flow | Local browser data and JSON export |

---

## 🌴 Design Language

<div align="center">

| Miami Blue | Electric Rose | Midnight Navy | Frosted Glass |
|:--:|:--:|:--:|:--:|
| `#42C9FF` | `#FF65AA` | `#0B1630` | Blur + transparency |

</div>

- 🌗 **Dark / light mode** with a Miami-inspired color palette
- ✨ **Liquid-glass-inspired** cards, gradients and soft-glow accents
- 📱 **Responsive layout** for desktop and mobile screens
- 🧭 A connected experience across the store, builder, lounge and admin views

## 🚀 Features

<details open>
<summary><b>🛍️ Gaming PC & Accessories Store</b></summary>

- Gaming PCs, PC components, casings, RAM, storage, monitors, keyboards, mice, headsets and accessories
- Product photos, search, category filtering and price sorting
- Cart, product details and wishlist interactions
- **Three-step checkout demo:** customer details → delivery or shop visit → payment preference / order request
- Requested delivery or collection date fields

</details>

<details open>
<summary><b>🧩 Custom PC Builder</b></summary>

- CPU, motherboard, GPU, RAM, SSD, PSU, case and optional cooler selection
- Product images and configurable prices in the builder
- Live total estimation and copyable quote
- Starter checks for CPU socket, DDR generation, case/board fit, GPU length and approximate PSU headroom
- Add selected configuration to the shopping cart

> Compatibility checks are preliminary—not a substitute for a final technician review.

</details>

<details open>
<summary><b>🎮 Private Gaming Lounge</b></summary>

- Private session date, start time, duration and game selection
- Sample rate: **LKR 1,000 per hour**
- Sample **LKR 500 advance** flow, with remaining balance shown
- Game artwork cards and booking history/management
- Basic booking conflict checks against data available in the same browser

> Payment references and booking statuses are **demo records only**. No real payment is collected or verified by this frontend.

</details>

<details open>
<summary><b>📊 Admin Management & POS</b></summary>

- Management-style dashboard with sidebar and summary cards
- Product catalog, prices, stock and builder component photos
- Employee management demo (add/edit/delete and role/status fields)
- Website order management and lounge booking review
- Point-of-sale demo: counter sales, discounts, payment type and printable receipts
- Sales and bill history, local stock adjustments and JSON exports

> Admin credentials are included for testing only. There is no secure server-side authorization in the prototype.

</details>

## 🖼️ Screenshots

<div align="center">

**Storefront** · **PC Builder** · **Gaming Lounge** · **POS Dashboard**

*Add your own real screenshots of the project here once captured. No mock screenshots are presented as live app images.*

</div>

**Suggested screenshot layout:** save images in `screenshots/` and replace this section with:

```md
![NEONRIG Storefront](screenshots/home.png)
![Custom PC Builder](screenshots/builder.png)
![Gaming Lounge Booking](screenshots/lounge.png)
![POS Dashboard](screenshots/pos.png)
```

## 🛠️ Tech Stack

| Layer | Technology |
|:--|:--|
| Structure | HTML5 |
| Styling | CSS3, gradients, backdrop blur and responsive media queries |
| Interactions | Vanilla JavaScript |
| Prototype persistence | Browser `localStorage` |
| Product imagery | External image URLs (internet connection required) |
| Development / preview | Google Chrome or another modern browser |

**No framework, build step or backend is required to preview the static prototype.**

## 💻 Quick Start

```bash
git clone https://github.com/methuuum/neonrig-gaming-store.git
cd neonrig-gaming-store
```

Open `index.html` in Google Chrome. If you downloaded a ZIP instead, extract it first and open the folder containing `index.html`, `style.css` and `app.js`.

> If your repository keeps these files in a subfolder, open the `index.html` inside that subfolder.

### Basic project structure

```text
neonrig-gaming-store/
├── index.html        # Storefront + app shell
├── style.css         # Miami theme and responsive styling
├── app.js            # Store, builder, lounge, checkout & admin logic
└── README.md         # Project documentation
```

*This tree describes the frontend app files; your repository may contain additional folders.*

## 🔐 Admin Management Demo

From the storefront, navigate to **Footer → Admin Demo**.

| Field | Demo value |
|:--|:--|
| Username | `1234` |
| Password | `1234` |

Explore dashboard, POS, sales & bills, products, orders, employee management, PC Builder parts and lounge bookings (depending on the version included in your repository).

> ⚠️ **Not production security.** These credentials are hardcoded for a local demo. Do **not** deploy this login as protection for real sales, customer records, staff data or inventory.

## 🔄 Demo Data & Sync — Important

The current frontend prototype stores changes in the **browser**, not in a shared online database. That means:

- Orders, products, bookings and staff demo records may persist locally in the same browser profile.
- Storefront and POS can reflect shared **local** data in that browser.
- **Different devices do not sync live.** A customer order from another phone will not automatically appear at the shop POS.
- Browser data can be lost if local storage is cleared or a different browser is used.
- The app does **not** process live card payments, verify bank transfers or guarantee real availability.

For commercial deployment, add a trusted backend, secure admin roles, server-validated inventory, real booking availability and payment-provider verification.

## 🗺️ Roadmap

- [x] Gaming storefront and categories
- [x] Custom PC Builder with initial compatibility checks
- [x] Dark / light Miami-themed UI
- [x] Three-step checkout prototype
- [x] Gaming lounge reservation demo and advance request
- [x] Admin and employee management demo
- [x] Browser-local POS and printable receipt demo
- [ ] Secure sign-in, roles and permissions
- [ ] Cloud database and multi-device real-time sync
- [ ] Payment gateway with verified callbacks / webhooks
- [ ] Server-side inventory allocation, bookings and order workflows
- [ ] Customer notifications, production policies and hardened deployment

## 🤝 Contributing

Suggestions, UI ideas and bug reports are welcome. Open an issue with a clear description and, when possible, screenshots or steps to reproduce.

## 👨‍💻 Creator

<div align="center">

**Built by Methum Nethmal**  
Gaming × Design × Software

[![GitHub](https://img.shields.io/badge/GitHub-methuuum-0B1630?style=for-the-badge&logo=github&logoColor=white)](https://github.com/methuuum)

</div>

---

<div align="center">

### ✦ DREAM BIG. BUILD LOUD. PLAY DIFFERENT. ✦

**NEONRIG** · Miami blue × rose · Made for gamers 🎮

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=110&color=0:051428,45:168FF0,100:FF5AAE" alt="Miami color footer" width="100%" />

</div>
