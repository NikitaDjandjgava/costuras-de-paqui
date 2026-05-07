# StitchPro Sewing Shop Management System
*Django, Django Unfold, PostgreSQL or SQLite.*

A complete management system for a bespoke sewing shop. The shop is called
"Costuras de Paqui" in Spanish and the user interface uses the brand name
**StitchPro**. The system covers customer registration, order intake,
garment level measurements, production tickets, ordered production stages,
employee assignment, damage and rework handling, payments and delivery. It
also exposes a customer facing self service portal and a separate employee
operations portal.

***
## Documentation

The full submission documents live in [`docs/`](./docs/):

1. [Problem Description](./docs/01_problem_description.md)
2. [Requirements Description](./docs/02_requirements_description.md)
3. [Normalized Database Design](./docs/03_database_design.md)
4. [Entity Relationship Diagram](./docs/04_erd.md)
5. [Workflow Documentation](./docs/05_workflows.md)
6. [Change Log](./docs/06_changelog.md)

***
## Quick start with SQLite

The default configuration uses SQLite, so no extra database setup is needed.

```bash
cd costuras-de-paqui

python -m venv venv
# On Windows
venv\Scripts\activate
# On macOS or Linux
source venv/bin/activate

pip install -r requirements.txt

cp .env.example .env

python manage.py migrate
python manage.py seed_data

python manage.py runserver
```

Then open one of the following entry points:

| Audience            | URL                                | Login                                                |
| ------------------- | ---------------------------------- | ---------------------------------------------------- |
| Customer portal     | http://127.0.0.1:8000/portal/      | `isabella@email.com` and `customer123`               |
| Employee portal     | http://127.0.0.1:8000/staff/login/ | `carlos.ruiz@stitchpro.com` and `staff123`           |
| Staff dashboard     | http://127.0.0.1:8000/dashboard/   | `admin` and `admin123`                               |
| Django Unfold admin | http://127.0.0.1:8000/admin/       | `admin` and `admin123`                               |

> The seeded staff users are `maria.lopez`, `carlos.ruiz`, `ana.torres`,
> `luis.morales`, `sofia.reyes` and `diego.vega`. Each one uses the
> `@stitchpro.com` domain and the password `staff123`.

***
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

The application also accepts a single `DATABASE_URL` value, which is the
form used by Railway and Heroku deployments through `dj-database-url`.

***
## Project layout

```
costuras-de-paqui/
* manage.py
* requirements.txt
* Procfile
* railway.toml
* .env.example
* docs/
* sewingshop/
* shop/
* templates/
```

The `sewingshop` package contains the Django settings, the URL
configuration and the WSGI entry point. The `shop` package contains the
domain models, the admin classes, the views, the forms and the management
commands. The `templates` directory contains the staff back office, the
employee portal and the public customer portal.

***
## Models implemented

The system has fifteen entities. See
[`docs/03_database_design.md`](./docs/03_database_design.md) and
[`docs/04_erd.md`](./docs/04_erd.md) for full details.

| #  | Model                | Purpose                                                       |
| -- | -------------------- | ------------------------------------------------------------- |
| 1  | Customer             | Customer master data, optionally linked to `auth.User`.       |
| 2  | Employee             | Staff member such as manager, tailor, cutter or finisher.     |
| 3  | EmployeeAvailability | Per day availability, leave or sickness.                      |
| 4  | ProductionStage      | Ordered list of stages such as cutting and sewing.            |
| 5  | CustomerOrder        | Order placed by a customer.                                   |
| 6  | OrderItem            | A single garment inside an order.                             |
| 7  | Measurement          | Garment measurements such as bust and waist.                  |
| 8  | WorkTicket           | Production ticket per garment.                                |
| 9  | TaskAssignment       | Assignment of an employee to a ticket.                        |
| 10 | TicketStatusHistory  | Append only stage change audit log.                           |
| 11 | DamageIncident       | Defect or incident reported on a ticket.                      |
| 12 | Payment              | A single payment against an order.                            |
| 13 | Delivery             | Delivery record with a one to one relation to the order.      |
| 14 | Material             | Reference catalog of fabric, thread, buttons and trim.        |
| 15 | OrderItemMaterial    | Bridge that records which materials and how much per garment. |

***
## Workflows

Seven workflows are documented step by step in
[`docs/05_workflows.md`](./docs/05_workflows.md):

1. **Customer order creation.** A receptionist registers the customer,
   creates an order, adds garment items and records measurements.
2. **Ticket creation and production follow up.** A staff member creates a
   work ticket, assigns an employee, walks the ticket through the
   production stages and marks it as completed.
3. **Order completion and delivery.** A staff member schedules the
   delivery, confirms the delivery and closes the order. The action is
   blocked while any damage incident on the order is still open.
4. **Quality control and damage resolution.** A staff member reports an
   incident, the affected ticket becomes blocked, a manager resolves the
   incident and the ticket resumes.
5. **Payments.** A staff member records advances, deposits, partial
   payments or final payments, and the payment status of the order is
   recomputed automatically.
6. **Customer self service booking.** A customer registers, places a
   booking and follows the production timeline of their order.
7. **Material tracking.** A staff member maintains a catalog of fabrics,
   threads and other materials, and records the materials and quantities
   used in each garment.

***
## Admin interface

The admin interface uses Django Unfold. The sidebar is grouped by
**Operations**, **Production**, **Finance and Delivery**, **Human
Resources**, **Materials** and **System**. Status, priority and payment
status badges are color coded on every list view. Inline editing is
configured for `OrderItem`, `Payment`, `WorkTicket`, `TaskAssignment`,
`TicketStatusHistory`, `DamageIncident`, `Measurement`,
`EmployeeAvailability` and `OrderItemMaterial`.

***
## Notes on Python 3.14

Django 4.2 LTS does not officially support Python 3.14 because the method
`django.template.context.BaseContext.__copy__` calls `copy(super())`,
which no longer works on Python 3.14. The project ships a small
compatibility shim in `shop/apps.py` inside `ShopConfig.ready` that
monkey patches the method only when the interpreter version is at least
3.14. The application therefore runs on Python 3.10, 3.11, 3.12, 3.13
and 3.14.

***
## Troubleshooting

```bash
# Port already in use
python manage.py runserver 8080

# Reset the SQLite database
rm db.sqlite3
python manage.py migrate
python manage.py seed_data

# Schema out of sync
python manage.py makemigrations
python manage.py migrate
```

***
## Tests

Unit tests live in `shop/tests.py` and cover customer registration, order
state transitions, ticket creation, damage handling, delivery and the
material catalog. Run them with:

```bash
python manage.py test shop
```
