# LONGX Wi-Fi Marketplace



> A prepaid Wi-Fi marketplace for Tanzania — connecting local hotspot owners with customers who need affordable, short-term internet access.

---

## 1. Overview

**LONGX Wi-Fi Marketplace** is a platform for buying and selling Wi-Fi internet access in small, prepaid bundles. Local hotspot owners ("providers") publish time-based packages, customers purchase them, and a platform operator manages the marketplace from an admin control center.

| Item | Value |
|---|---|
| Project name | LONGX Wi-Fi Marketplace |
| Repository | `WIFI-MARKETPLACE-` |
| Version | 1.0.0 |
| Market | Tanzania (prices in TZS) |
| Platform | Web dashboard + Android app (Capacitor) |
| Status | Early-stage prototype / MVP foundation |

The current build is the **operator dashboard and package catalog**. Provider onboarding, mobile-money payments, customer checkout, and router provisioning are planned but not yet implemented.

---

## 2. Problem & intent

Internet access in many Tanzanian communities is fragmented: hotspot owners have bandwidth to resell but no easy way to reach customers or collect payment, while customers want small, affordable, prepaid amounts of access rather than long contracts.

LONGX is intended to be the **commerce and discovery layer** between those two sides:

- Providers list their networks and packages.
- Customers find and buy access nearby.
- The platform handles payment, records the sale, and (eventually) provisions access on the provider's hotspot.
- The operator earns a commission on transactions.

The platform is not a router firmware or ISP billing system; it is a marketplace that sits on top of existing provider infrastructure.

---

## 3. Actors

| Actor | Description | Current support |
|---|---|---|
| **Platform operator** | Runs the marketplace, approves providers, monitors packages, transactions, and network health. | Admin dashboard implemented |
| **Provider** | A business or community hotspot owner who sells internet packages. | Data model only (no portal or login) |
| **Customer** | An end user who buys a prepaid package and receives time-limited access. | Data model only (no customer app or checkout) |

The UI identifies the signed-in persona as **LONGX Admin — Platform Owner**, so the existing interface is the operator console, not the customer storefront.

---

## 4. Core concepts

| Term | Meaning |
|---|---|
| **Provider** | A vetted hotspot business. Starts as `pending`, becomes active after approval. |
| **Package** | A sellable unit of access: a name, price, and duration in hours. |
| **Duration** | Length of access granted by a package, in hours (e.g. 24, 168, 720). |
| **Transaction** | A purchase record linking a customer, a package, an amount, and a payment status. |
| **Payment status** | Lifecycle of a purchase (`pending` → paid), designed for asynchronous mobile money. |

### Example packages (demo seed data)

| Package | Price (TZS) | Duration |
|---|---|---|
| LONGX Daily | 1,000 | 24 hours |
| LONGX Weekly | 5,000 | 168 hours (7 days) |
| LONGX Monthly | 20,000 | 720 hours (30 days) |

---

## 5. Architecture

```
┌──────────────────────────────┐
│  React SPA (Vite)            │
│  Admin dashboard             │
└──────────────┬───────────────┘
               │  HTTP / JSON
               ▼
┌──────────────────────────────┐
│  Express 5 API               │
│  backend/server.js           │
└──────────────┬───────────────┘
               │  sql.js (SQLite in WASM)
               ▼
┌──────────────────────────────┐
│  backend/data/longx.db       │
│  File-based SQLite database  │
└──────────────────────────────┘

React SPA ──► Capacitor 8 ──► Android APK (WebView)
```

The backend is a single Express process. The database is SQLite compiled to WebAssembly (`sql.js`); it lives in memory at runtime and is exported to a file for persistence. This keeps the MVP dependency-free and portable, at the cost of single-process operation and manual save calls.

---

## 6. Repository structure

```
WIFI-MARKETPLACE-/
├── backend/
│   ├── server.js                 # Express app and API routes
│   ├── seed.js                   # Inserts demo packages
│   ├── src/config/db.js          # Schema + sql.js lifecycle
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── App.jsx               # Dashboard UI (single component)
│   │   ├── main.jsx              # React entry point
│   │   └── style.css             # Dashboard styles
│   ├── android/                  # Capacitor Android project
│   ├── public/
│   ├── capacitor.config.json
│   └── package.json
├── .github/workflows/
│   └── android-apk.yml           # Builds and uploads debug APK
├── docs/
│   └── PROJECT_DESCRIPTION.md    # This document
├── package.json                  # Root metadata (no workspaces)
└── README.md
```

---

## 7. Technology stack

| Layer | Technology | Version |
|---|---|---|
| Frontend UI | React | 19.3 |
| Build tool | Vite | 8.3 |
| Icons | lucide-react | 1.80 |
| Linting | Oxlint | 1.90 |
| Backend | Node.js + Express | 5.3 |
| Database | SQLite via `sql.js` | 1.17 |
| Auth libraries (installed, unused) | bcryptjs, jsonwebtoken | 3.0 / 9.0 |
| Mobile wrapper | Capacitor | 8.6 |
| Android | Java 21, Gradle 8.14, AGP 8.13, SDK 36 (min 24) | — |

---

## 8. Data model

Defined in `backend/src/config/db.js`.

### `users`
| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER | Primary key |
| `full_name` | TEXT | Required |
| `email` | TEXT | Unique, required |
| `password_hash` | TEXT | Required (auth not yet implemented) |
| `role` | TEXT | Defaults to `customer` |
| `created_at` | TEXT | Auto timestamp |

### `providers`
| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER | Primary key |
| `business_name` | TEXT | Required |
| `contact_phone` | TEXT | Optional |
| `location` | TEXT | Optional |
| `status` | TEXT | Defaults to `pending` |
| `created_at` | TEXT | Auto timestamp |

### `wifi_packages`
| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER | Primary key |
| `provider_id` | INTEGER | FK → `providers.id` (nullable) |
| `name` | TEXT | Required |
| `price` | REAL | Amount in TZS |
| `duration_hours` | INTEGER | Access length |
| `description` | TEXT | Optional |
| `status` | TEXT | Defaults to `active` |

### `transactions`
| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER | Primary key |
| `user_id` | INTEGER | FK → `users.id` |
| `package_id` | INTEGER | FK → `wifi_packages.id` |
| `amount` | REAL | Charged amount |
| `payment_method` | TEXT | Intended for mobile money |
| `payment_status` | TEXT | Defaults to `pending` |
| `created_at` | TEXT | Auto timestamp |

---

## 9. API

Base URL: `http://localhost:5000` (configurable via `PORT`).

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API metadata (name, status, version) |
| GET | `/api/health` | Health check |
| GET | `/api/packages` | List active packages, newest first |

### `GET /api/packages` — sample response

```json
[
  {
    "id": 3,
    "provider_id": null,
    "name": "LONGX Monthly",
    "price": 20000,
    "duration_hours": 720,
    "description": "Internet access for 30 days",
    "status": "active"
  }
]
```

---

## 10. Frontend

The dashboard is a single React component (`frontend/src/App.jsx`) with a responsive dark theme. It contains:

- **Sidebar** with sections: Dashboard, Marketplace, Providers, Customers, Packages, Transactions, Network, Settings.
- **Top bar** with breadcrumb, search, notification button, and avatar.
- **Summary cards**: customers, active providers, marketplace packages, platform revenue.
- **Marketplace overview**: static revenue chart.
- **Network status**: API connection indicator and service health rows.
- **Wi-Fi marketplace table**: populated live from `GET /api/packages`.

At present, only the Dashboard view is fully rendered; selecting other menu items changes the page heading but does not load a different view. Summary figures, the chart, and network health are placeholder values.

---

## 11. Mobile app

The frontend is wrapped with Capacitor for Android:

- **App ID:** `tz.longx.wifimarketplace`
- **App name:** LONGX WIFI MARKETPLACE
- **Web directory:** `dist`

The GitHub Actions workflow `.github/workflows/android-apk.yml` builds the web bundle, syncs Capacitor, compiles a debug APK, and uploads it as a build artifact on pushes to `main`.

---

## 12. Running locally

### Prerequisites
- Node.js (LTS) and npm
- Java 21 + Android SDK (only for the Android build)

### Backend

```bash
cd backend
npm install
npm run start        # http://localhost:5000
```

Seed demo packages (optional):

```bash
node seed.js
```

### Frontend

```bash
cd frontend
npm install
npm run dev          # Vite dev server
```

### Android APK

```bash
cd frontend
npm run build
npx cap sync android
cd android
./gradlew assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

### Environment variables

| Variable | Used by | Purpose |
|---|---|---|
| `PORT` | Backend | API port (default `5000`) |
| `VITE_API_URL` | Frontend | API base URL (planned; currently hardcoded) |

---

## 13. Current status

| Capability | Status |
|---|---|
| Admin dashboard UI | Implemented (visual prototype) |
| Package catalog API | Implemented |
| SQLite schema | Implemented |
| Demo seed data | Implemented |
| Android APK build | Implemented (debug only) |
| Provider portal / onboarding | Planned |
| Customer app / checkout | Planned |
| Authentication & roles | Planned (dependencies installed) |
| Mobile money payments | Planned (`payment_method`, `payment_status` stubs) |
| Router / captive-portal provisioning | Planned ("Router integration: Not configured") |
| Provider payouts / commissions | Not modeled |
| Automated tests | Not present |

---

## 14. Intended end-to-end flow

The full product vision, once the missing pieces are built:

1. **Provider signs up** and submits business details.
2. **Operator approves** the provider (`pending` → active).
3. **Provider publishes packages** (price + duration).
4. **Customer opens the app**, browses available packages, and selects one.
5. **Customer pays** via mobile money; the transaction moves from `pending` to paid.
6. **Access is provisioned** on the provider's hotspot for the package duration.
7. **Operator monitors** sales, provider performance, and network health; providers are paid out minus the platform commission.

---

## 15. Roadmap

**Phase 1 — Foundation (current)**
- Admin dashboard and package catalog
- Database schema and demo data
- Android build pipeline

**Phase 2 — Marketplace core**
- Authentication and role-based access
- Provider onboarding and approval
- Provider and package management
- Customer purchase flow

**Phase 3 — Payments & access**
- Mobile money integration (e.g. M-Pesa, Tigo Pesa, Airtel Money, Halopesa, or an aggregator)
- Transaction lifecycle and receipts
- Hotspot provisioning (captive portal / router integration)

**Phase 4 — Scale & operations**
- Commissions and provider payouts
- Analytics and reporting
- Location-based discovery
- Release-signed mobile builds, monitoring, and automated tests

---

## 16. Known limitations

- The backend does not create its data directory on a fresh clone, so the first run can fail until `backend/data/` exists.
- The frontend calls `http://localhost:5000` directly, which does not work from an installed APK or an HTTPS deployment.
- Dashboard statistics and network health are placeholder values, not live data.
- Menu sections other than Dashboard are not implemented as separate views.
- The database is stored as a single exported file in a single process; there is no concurrency handling or transactional persistence layer.

---

## 17. Glossary

- **TZS** — Tanzanian shilling.
- **Hotspot** — A Wi-Fi access point operated by a provider.
- **Captive portal** — A login/payment page shown to users before internet access is granted.
- **Mobile money** — Phone-based payment systems widely used in Tanzania.
- **MVP** — Minimum viable product; the smallest build that demonstrates the product's value.
