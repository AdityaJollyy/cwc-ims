# CWC Inventory Management System

A web app for tracking an office's IT equipment and supplies: employees, assets, who has what, bulk consumables like toner and cables, and ready-made reports with Excel export. Built for the Central Warehousing Corporation (CWC).

Built with React, Node.js/Express and PostgreSQL.

## What it does

- Keeps one register of **employees** and every **asset** (desktops, laptops, printers, UPS units and more).
- Records **who each asset is assigned to**, when, and in what condition it came back.
- Tracks **bulk inventory** (consumables) by quantity: stock in, stock out, damaged, issued to people and returned.
- Lets admins define **categories with their own custom fields** (for example RAM and processor for a desktop) without changing the database.
- Shows a **dashboard** with live counts and alerts, and produces **reports** that download as Excel files.

## Features

### Dashboard
- Counts of active employees, total assets, and assets by status (available, assigned, under repair, damaged, retired).
- Number of consumables and how many are low on stock (fewer than 10 usable units).
- **Maintenance alerts** for assets older than 5 years (by purchase date, or the date added), excluding retired ones.
- Recent assignment and return activity.

### Employees
- Add, edit, archive, unarchive and delete employees (name, optional unique employee code, division, designation, mobile).
- Search by name, employee code, division or designation; filter by division and by active or archived.
- An employee can't be deleted while they still hold an asset.
- Detail drawer with the employee's current equipment and full history.
- Create a new asset and assign it to the employee in one step.

### Assets
- Each asset has a category, product name, model, serial number, asset number, purchase date, warranty expiry, remarks and a status.
- **Custom fields per category** (text, number, date, yes/no or dropdown), stored as JSON on the asset.
- Search by product name, serial number or asset number; filter by category, status and age in years.
- Change status (available, under repair, damaged, retired). "Assigned" is set only through an assignment.

### Assignments
- Assign an available asset to an employee, optionally filling in its serial or asset number at the same time.
- Return an asset as **good** (back to available) or **damaged** (marked damaged).
- Full assignment history; returned records can be deleted.

### Bulk inventory (consumables)
- Items tracked by quantity, with current stock and a separate damaged count.
- Stock in, stock out and mark as damaged, each saved as a transaction with notes.
- Issue items to an employee as **returnable** (can come back, including partial returns) or **consumed on issue**.
- Transaction history per item.

### Categories
- Comes with 8 categories: Desktop, Laptop, Printer, UPS, Monitor, Scanner, Networking, Phone.
- Desktop, Laptop, Printer and UPS come with ready-made custom fields.
- Add, edit and delete categories and their fields.

### Reports and Excel export
Seven reports, each viewable in the app:

1. Employee-wise assets
2. Category-wise summary
3. Asset status
4. Assignment history
5. Consumable stock
6. Bulk inventory transactions
7. Damaged assets

Five of them (employees, assets, assignments, stock, bulk inventory transactions) can be downloaded as styled `.xlsx` files.

### Users and roles
- Three roles: **super_admin**, **admin** and **viewer**.
  - Viewers can see everything but change nothing.
  - Admins can add, edit and delete data.
  - Super admins can also manage user accounts.
- A one-time **setup page** creates the first super admin; it only works while there are no users.
- Super admins can deactivate accounts; deactivated users can't log in.
- The last super admin can't be demoted or deleted.
- User management is available through the API (`/api/users`); there is no screen for it yet.

### Security
- JWT login (sent as a `Bearer` token), passwords hashed with bcrypt.
- Helmet security headers, CORS limited to the client URL.
- Rate limiting on the whole API, with a stricter limit on the auth routes.
- Request bodies validated with Zod.

## Tech stack

| Part | Tools |
| --- | --- |
| Frontend | React 19, Vite 8, Tailwind CSS 4, React Router 7, TanStack Query, React Hook Form + Zod, Axios |
| Backend | Node.js, Express 5, `pg` (raw SQL), Zod, JSON Web Tokens, bcryptjs, ExcelJS, Helmet, express-rate-limit, Morgan |
| Database | PostgreSQL (UUID keys via `pgcrypto`, JSONB custom fields, `updated_at` triggers) |

## Architecture

```mermaid
flowchart LR
    UI[React client] -->|Axios + Bearer JWT| API[Express API /api]
    API --> MW[Auth, role check, Zod validation, rate limit]
    MW --> CT[Controllers]
    CT --> SV[Services: business rules]
    SV --> RP[Repositories: SQL]
    RP --> DB[(PostgreSQL)]
```

The server is split into layers: **routes → controllers → services → repositories**. A central error handler turns database errors (duplicate value, missing reference, missing field, bad id) and token errors into clear JSON messages.

### Database tables

`users`, `categories`, `category_fields`, `employees`, `assets`, `assignments`, `consumables`, `stock_transactions`, `consumable_assignments`

## Project structure

```
cwc-ims/
├── schema.sql              # All tables, indexes and triggers
├── seed.js                 # Runs schema.sql and adds the default categories
├── .env.example            # Server environment variables (copy to server/.env)
├── server/
│   └── src/
│       ├── server.js       # Starts the API
│       ├── app.js          # Middleware, routes, error handling
│       ├── config/         # Database pool
│       ├── routes/
│       ├── controllers/
│       ├── services/
│       ├── repositories/
│       ├── validators/     # Zod schemas
│       ├── middlewares/    # auth, roles, validation, error handler
│       └── utils/          # ApiError, ApiResponse, pagination, Excel exporter
└── client/
    └── src/
        ├── api/            # Axios instance and API calls
        ├── features/       # auth, dashboard, employees, assets, assignments,
        │                   # consumables, categories, reports
        ├── components/     # Layout and shared UI
        ├── hooks/, lib/, store/, utils/
        └── App.jsx         # Routes
```

## Getting started

### Prerequisites

- Node.js 20.19 or newer (needed by Vite 8)
- A PostgreSQL database (local or hosted, such as Supabase)

### 1. Install

```bash
git clone https://github.com/AdityaJollyy/cwc-ims.git
cd cwc-ims
npm install                 # root: used by seed.js
cd server && npm install
cd ../client && npm install
cd ..
```

### 2. Server environment

Copy the root example into the server folder. Both the server and `seed.js` read `server/.env`.

```bash
cp .env.example server/.env
```

| Variable | What it is |
| --- | --- |
| `PORT` | API port (default `3000`) |
| `NODE_ENV` | `development` or `production` |
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Secret used to sign login tokens. Use a long random value. |
| `JWT_EXPIRES_IN` | Token lifetime, for example `7d` |
| `CLIENT_URL` | Frontend URL allowed by CORS (the client runs on `http://localhost:5174`) |
| `RATE_LIMIT_WINDOW_MS` | Rate-limit window in milliseconds |
| `RATE_LIMIT_MAX` | Max requests per window for the API |
| `AUTH_RATE_LIMIT_MAX` | Max login attempts per window |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_ANON_KEY` | Listed in the example but not used by the code yet; you can leave them empty |

### 3. Create the tables and default categories

```bash
node seed.js
```

### 4. Client environment

```bash
cp client/.env.example client/.env
```

| Variable | What it is |
| --- | --- |
| `VITE_API_URL` | API base URL, for example `http://localhost:3000/api` |

If you leave `VITE_API_URL` empty, the client calls `/api` and Vite's dev proxy forwards it. Check the `proxy` target in `client/vite.config.js`: it points to a deployed server, with the localhost line commented out.

### 5. Run

In two terminals:

```bash
cd server && npm run dev
```

```bash
cd client && npm run dev
```

Open [http://localhost:5174/setup](http://localhost:5174/setup) to create the first super admin, then log in.

## Scripts

| Folder | Command | What it does |
| --- | --- | --- |
| root | `node seed.js` | Create tables and default categories |
| server | `npm run dev` | Start the API with nodemon |
| server | `npm start` | Start the API with Node |
| client | `npm run dev` | Start the Vite dev server on port 5174 |
| client | `npm run build` | Build for production |
| client | `npm run preview` | Preview the production build |
| client | `npm run lint` | Run ESLint |

## API overview

All routes are under `/api` and need a login token, except `/auth/login` and `/auth/setup`. A health check is at `/health`.

| Area | Base path |
| --- | --- |
| Auth | `/auth` (`login`, `logout`, `me`, `setup`) |
| Employees | `/employees` |
| Categories and fields | `/categories`, `/categories/:id/fields` |
| Assets | `/assets` |
| Assignments | `/assignments` |
| Consumables | `/consumables` |
| Dashboard | `/dashboard` (`stats`, `activity`, `maintenance-alerts`) |
| Reports | `/reports` |
| Excel export | `/export` |
| Users | `/users` (super admin only) |

List endpoints are paginated (25 per page by default, up to 100).

## Deployment

The client includes a `vercel.json` that sends every route to `index.html`, so it can be hosted as a single-page app on Vercel. The server runs anywhere Node.js does; set the same environment variables there.

## Known limitations

- Multi-step changes (such as assigning an asset and updating its status) don't run inside a database transaction yet.
- There's no screen for managing users; use the `/api/users` endpoints.
