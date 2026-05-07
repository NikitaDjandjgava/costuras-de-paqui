# 2. Requirements Description

This document describes the **functional and non-functional requirements** that
the implementation actually satisfies. Every requirement listed here is backed
by code in this repository (model, view, admin, template) and by demo data in
`shop/management/commands/seed_data.py`.

## 2.1 Required technologies (from the brief)

| Requirement                                | How it is met                                                       |
| ------------------------------------------ | ------------------------------------------------------------------- |
| Django as the main backend framework       | `Django>=4.2,<5.0` in `requirements.txt`, `sewingshop/settings.py`, `shop/` app |
| Relational database                        | PostgreSQL by default; SQLite fallback through `USE_SQLITE=True`    |
| Django ORM for model design                | All entities are `models.Model` subclasses in `shop/models.py`      |
| Django Unfold integrated into admin        | `unfold` is the first entry in `INSTALLED_APPS`; configured in `UNFOLD = { ... }`; every `ModelAdmin` extends `unfold.admin.ModelAdmin` |
| Additional tools only as complements       | `whitenoise`, `gunicorn`, `dj-database-url`, `python-decouple`      |

## 2.2 Functional modules

### 2.2.1 Customer Management

- register customers (`Customer` model, `customer_create` view at `/customers/new/`,
  also self-registration at `/portal/register/`)
- store contact info: `first_name`, `last_name`, `phone`, `email`, `address`
- store preferences in a `notes` text field
- order history per customer is shown on `/customers/<id>/` and on
  `/portal/dashboard/`
- staff search and filter via the customer list page and the Django Unfold admin

### 2.2.2 Order Management

- create orders with `order_create` (`/orders/new/`) or via the public booking
  form (`/portal/book/`)
- each order is linked to exactly one customer (`CustomerOrder.customer` FK,
  `on_delete=PROTECT`)
- record `order_date`, `due_date`, `status`, `priority`, `payment_option`,
  `subtotal_amount`, `order_discount_*`, `final_amount`, `payment_status`,
  `notes`
- one or more garments / items inside an order (`OrderItem`, FK with
  `related_name='items'`)
- edit and update via `order_edit` and `order_status_update`
- amounts are recomputed via `order.recalculate_amounts()` whenever an order
  item is added or edited

### 2.2.3 Ticket / Work Order Management

- one or more `WorkTicket` rows per `OrderItem` (`tickets` reverse manager)
- ticket fields: `ticket_code` (auto-generated `TKT-#####`), `current_stage`,
  `priority`, `status`, `deadline`, `design_notes`, `observations`,
  `created_date`, `created_at`, `updated_at`
- garment type, fabric, color, design notes inherited via `order_item`
  relationship
- assigned employee tracked through `TaskAssignment`
- production status tracked through `WorkTicket.status` and through
  `current_stage`
- priority and deadline are mandatory fields on the form
- overdue detection via `WorkTicket.is_overdue` property

### 2.2.4 Production Tracking

- ordered list of stages stored in `ProductionStage` (`stage_order` integer)
- seed: `Order Received`, `Design Confirmed`, `Cutting`, `Sewing`, `Finishing`,
  `Quality Check`, `Ready for Delivery`, `Delivered`
- every stage change creates a `TicketStatusHistory` row
  (`shop.views.ticket_update_stage`, `shop.views.emp_update_stage`,
  `shop.views.ticket_create`)
- the customer-facing portal renders this history as a timeline in
  `templates/portal/order_detail.html`

### 2.2.5 Delivery and Completion

- when all tickets of an order item are completed and all order items are
  completed, the order is moved to `ready_for_delivery`
- a single `Delivery` row per order (`OneToOneField`)
- `Delivery.delivery_date`, `delivery_method` (pickup, home_delivery, courier),
  `received_by`, `comments`, `is_delivered`
- confirming the delivery (`delivery_confirm` view) flips the order to
  `delivered` and propagates `item_status='delivered'` to all order items

### 2.2.6 Material Tracking

- a `Material` reference catalog (name, category, color, default unit,
  supplier, unit cost, notes, is_active)
- materials used per garment recorded in `OrderItemMaterial`
  (`order_item`, `material`, `quantity`, `unit`, `color_override`, `notes`)
- staff CRUD on the catalog at `/materials/`, `/materials/new/`,
  `/materials/<id>/edit/`
- per-garment material entry at `/items/<id>/materials/add/` and removal at
  `/item-materials/<id>/remove/`
- materials are visible inline on the order detail page and inside the
  Django Unfold admin (both as a stand-alone screen and as an inline on
  `OrderItem`)
- catalog rows that have already been used are protected from deletion
  (`on_delete=PROTECT`)

### 2.2.7 Reporting / Monitoring

- staff dashboard `/dashboard/` shows: totals, in-production, delivered,
  overdue, pending, blocked tickets, due-soon (next 3 days), urgent ticket
  list, production pipeline distribution
- reports page `/reports/` shows: orders by status, overdue list, top customers
  by order count, total revenue (invoiced vs. paid), unresolved damage
  incidents, tickets per stage
- employee dashboard `/staff/dashboard/` shows: my open tickets, my urgent
  tickets, completions today, shop-wide overdue counter, pipeline distribution
- Django Unfold admin offers list filtering, search, date hierarchies and
  inline editing on every model

## 2.3 Workflow requirements

The brief asks for at least three documented workflows. Six are implemented:

1. **Customer Order Creation** (Workflow 1)
2. **Ticket Creation and Production Follow-up** (Workflow 2)
3. **Order Completion and Delivery** (Workflow 3)
4. **Quality Control / Damage Resolution** (Workflow 4 — extra)
5. **Payments** (Workflow 5 — extra)
6. **Customer Self-Service Booking** (Workflow 6 — extra, public portal)

See `docs/05_workflows.md` for the step-by-step description of each workflow.

## 2.4 Database requirements

- main entities are clearly identified (15 main domain entities + the auth
  User, see `docs/03_database_design.md`)
- relationships are explicit through Django ORM `ForeignKey` / `OneToOneField`
  fields
- primary keys are `BigAutoField` (`id`); foreign keys point to `id`
- normalisation: 3rd Normal Form (justified in `docs/03_database_design.md`)
- the database supports the full business logic described above

## 2.5 Business rules implemented

| Business rule                                                            | Where it is enforced                                                |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| An order belongs to **one** customer                                     | `CustomerOrder.customer = ForeignKey(Customer, on_delete=PROTECT)` |
| An order may contain **multiple** garments                               | `OrderItem.order = ForeignKey(CustomerOrder, related_name='items')` |
| Each garment may have **one or more** measurements                       | `Measurement.order_item = ForeignKey(OrderItem)`                    |
| Each garment may generate **one or more** production tickets             | `WorkTicket.order_item = ForeignKey(OrderItem, related_name='tickets')` |
| Tickets must always have a current status                                | `WorkTicket.status` has `default='open'`, never null                |
| Completed orders should not remain in active production                  | When all items reach a terminal status, order is set to `completed`/`ready_for_delivery` (see `views.ticket_update_stage` and `views.emp_complete_ticket`) |
| Delivered orders must store a delivery date                              | `Delivery.delivery_date` is required (default `timezone.now`)       |
| Due dates must be tracked                                                | `CustomerOrder.due_date`, `WorkTicket.deadline`                     |
| Overdue orders/tickets must be detectable                                | `CustomerOrder.is_overdue`, `WorkTicket.is_overdue`, dashboard widgets |
| Status changes should be auditable                                       | `TicketStatusHistory` is created on every stage update             |
| Production assignments linked to employees                               | `TaskAssignment(ticket, employee, assignment_status)`               |
| When a damage incident is opened, the ticket becomes `blocked`           | `views.damage_incident_create`                                      |
| When the last unresolved damage incident is resolved, the ticket resumes | `views.damage_incident_resolve`                                     |
| **A damaged item must be resolved before delivery** (PDF rule #10)       | `views.delivery_create` and `views.delivery_confirm` block the action and surface an error if any unresolved `DamageIncident` exists on the order |
| **An order must contain at least one item before activation** (PDF rule #2) | `views.order_status_update` rejects any transition out of `draft` when the order has zero `OrderItem` rows |

## 2.6 Non-functional requirements

- **Portability**: PostgreSQL or SQLite. The project picks its database driver
  through `python-decouple` from environment variables (`USE_SQLITE`,
  `DATABASE_URL`, `DB_*`).
- **Deployability**: a `Procfile`, `railway.toml` and `gunicorn` are committed,
  and `whitenoise` serves static files in production.
- **Cross-platform**: the seed command produces only ASCII output, so it runs
  on Windows (`cp1252`), macOS and Linux.
- **Python compatibility**: a small compat shim in `shop/apps.py` keeps
  Django 4.2 templates working on Python 3.14, where
  `BaseContext.__copy__` would otherwise fail.
- **Security**: CSRF middleware enabled; password validators enabled;
  `SECRET_KEY` and `DEBUG` read from environment; admin authentication
  required for all staff routes.
