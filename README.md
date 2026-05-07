# StitchPro — Sewing Shop Management System
*Django + Django Unfold + PostgreSQL / SQLite*

A complete management system for a bespoke sewing shop ("Costuras de Paqui",
branded **StitchPro** in the UI). It covers customer registration, order
intake, garment-level measurements, production tickets, ordered production
stages, employee assignment, damage / rework handling, payments, and
delivery — including a customer-facing self-service portal and an
employee-only operations portal.

---

## Documentation

The full submission documents live in [`docs/`](./docs/):

1. [Problem Description](./docs/01_problem_description.md)
2. [Requirements Description](./docs/02_requirements_description.md)
3. [Normalized Database Design](./docs/03_database_design.md)
4. [Entity-Relationship Diagram (ERD)](./docs/04_erd.md)
5. [Workflow Documentation](./docs/05_workflows.md)
6. [Change Log of this iteration](./docs/06_changelog.md)

---

## Quick start (SQLite, no database setup needed)

```bash
# 1. clone, then enter the project
cd costuras-de-paqui

# 2. virtual env
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

# 3. dependencies
pip install -r requirements.txt

# 4. environment (SQLite is the default)
cp .env.example .env

# 5. migrations + demo data
python manage.py migrate
python manage.py seed_data

# 6. run
python manage.py runserver
```

Then open one of:

| Audience          | URL                                | Login                                           |
| ----------------- | ---------------------------------- | ----------------------------------------------- |
| Customer (public) | http://127.0.0.1:8000/portal/      | `isabella@email.com` / `customer123`            |
| Employee portal   | http://127.0.0.1:8000/staff/login/ | `carlos.ruiz@stitchpro.com` / `staff123` (any of the seeded employees works) |
| Staff dashboard   | http://127.0.0.1:8000/dashboard/   | `admin` / `admin123`                            |
| Django Unfold admin | http://127.0.0.1:8000/admin/     | `admin` / `admin123`                            |

> The seeded staff users are: `maria.lopez`, `carlos.ruiz`, `ana.torres`,
> `luis.morales`, `sofia.reyes`, `diego.vega` (all `@stitchpro.com`,
> password `staff123`).

---

## Using PostgreSQL instead of SQLite

```bash
# .env
USE_SQLITE=False
DB_NAME=sewingshop_db
DB_USER=postgres
DB_PASSWORD=yourpassword
DB_HOST=localhost
DB_PORT=5432
```

```bash
psql -U postgres -c "CREATE DATABASE sewingshop_db;"
python manage.py migrate
python manage.py seed_data
python manage.py runserver
```

The application also accepts a single `DATABASE_URL` (used by Railway/Heroku
deployments via `dj-database-url`).

---

## Project layout

```
costuras-de-paqui/
├── manage.py
├── requirements.txt
├── Procfile                  # Heroku/Railway entry point
├── railway.toml              # Railway deployment config
├── .env.example
├── docs/                     # Submission documents
│   ├── 01_problem_description.md
│   ├── 02_requirements_description.md
│   ├── 03_database_design.md
│   ├── 04_erd.md
│   ├── 05_workflows.md
│   └── 06_changelog.md
├── sewingshop/               # Django project
│   ├── settings.py           # Django + Unfold + DB config
│   ├── urls.py
│   └── wsgi.py
├── shop/                     # Main app
│   ├── models.py             # 13 entities (see ERD)
│   ├── admin.py              # Unfold-powered ModelAdmin classes
│   ├── views.py              # Staff, employee and customer-portal views
│   ├── forms.py              # ModelForms for every workflow
│   ├── urls.py
│   ├── apps.py               # Includes a Python 3.14 compat shim for Django 4.2
│   ├── migrations/
│   └── management/commands/
│       └── seed_data.py      # Demo data
└── templates/
    ├── shop/                 # Staff dashboards & forms (Bootstrap 5)
    ├── employee/             # Employee-only portal (dark theme)
    ├── portal/               # Public customer portal (warm cream theme)
    └── registration/login.html
```

---

## Models implemented

15 entities. See [`docs/03_database_design.md`](./docs/03_database_design.md)
and [`docs/04_erd.md`](./docs/04_erd.md) for full details.

| #  | Model                | Purpose                                                 |
| -- | -------------------- | ------------------------------------------------------- |
| 1  | Customer             | Customer master data, optionally linked to `auth.User`  |
| 2  | Employee             | Staff member (manager, tailor, cutter, finisher, QC, …) |
| 3  | EmployeeAvailability | Per-day availability/leave/sickness                     |
| 4  | ProductionStage      | Ordered list of stages (cutting, sewing, …)              |
| 5  | CustomerOrder        | Order placed by a customer                              |
| 6  | OrderItem            | A single garment inside an order                        |
| 7  | Measurement          | Garment measurements (bust, waist, …)                    |
| 8  | WorkTicket           | Production ticket per garment                           |
| 9  | TaskAssignment       | Assignment of an employee to a ticket                   |
| 10 | TicketStatusHistory  | Append-only stage-change audit log                      |
| 11 | DamageIncident       | Defect/incident reported on a ticket                    |
| 12 | Payment              | A single payment against an order                       |
| 13 | Delivery             | Delivery record (1:1 with order)                        |
| 14 | Material             | Reference catalog (fabric, thread, button, lining, …)    |
| 15 | OrderItemMaterial    | Bridge: which material(s) — and how much — per garment   |

---

## Workflows

Seven workflows are documented step-by-step in
[`docs/05_workflows.md`](./docs/05_workflows.md):

1. **Customer Order Creation** — register customer → create order → add
   garments → record measurements.
2. **Ticket Creation and Production Follow-up** — create work ticket →
   assign employee → walk it through stages → mark completed.
3. **Order Completion and Delivery** — schedule delivery → confirm delivery
   → close the order. Blocked when any unresolved damage exists.
4. **Quality Control / Damage Resolution** — report incident → ticket auto
   blocks → manager resolves → ticket resumes.
5. **Payments** — record advances/deposits/partials/final → payment status
   syncs.
6. **Customer Self-Service Booking** — customer registers, places a booking,
   follows their order's production timeline.
7. **Material Tracking** — maintain a catalog of fabrics/threads/buttons,
   record materials and quantities used per garment.

---

## Admin (Django Unfold)

- Custom sidebar grouped by *Operations / Production / Finance & Delivery /
  Human Resources / System*.
- Color-coded status, priority, payment-status badges on every list view.
- Inline editing for `OrderItem`, `Payment`, `WorkTicket`,
  `TaskAssignment`, `TicketStatusHistory`, `DamageIncident`, `Measurement`,
  `EmployeeAvailability`.
- Search and date-hierarchy on every model.
- Custom purple StitchPro brand palette.

---

## Notes on Python 3.14

The current Django 4.2 LTS does not officially support Python 3.14, because
`django.template.context.BaseContext.__copy__` calls `copy(super())` which
no longer works on Python 3.14. The project ships a small compatibility
shim in `shop/apps.py` (`ShopConfig.ready`) that monkey-patches the
method only when running on Python ≥ 3.14, so the app runs on Python 3.10,
3.11, 3.12, 3.13 and 3.14.

---

## Troubleshooting

```bash
# port already in use
python manage.py runserver 8080

# reset the SQLite database
rm db.sqlite3
python manage.py migrate
python manage.py seed_data

# DB schema out of sync
python manage.py makemigrations
python manage.py migrate
```
