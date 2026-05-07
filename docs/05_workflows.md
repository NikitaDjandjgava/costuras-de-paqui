# 5. Workflow Documentation

This document walks through every workflow that the application implements,
mapping each step to a concrete URL/route, view function and template. The
URLs assume the development server runs at `http://127.0.0.1:8000/`.

| #  | Workflow                              | Primary actor              | Where it lives                              |
| -- | ------------------------------------- | -------------------------- | ------------------------------------------- |
| 1  | Customer Order Creation               | Shop staff                 | `/customers/`, `/orders/`                   |
| 2  | Ticket Creation and Production Follow-up | Shop staff + Employee   | `/tickets/`, `/staff/`                      |
| 3  | Order Completion and Delivery         | Shop staff                 | `/orders/<id>/`                             |
| 4  | Quality Control / Damage Resolution   | Shop staff                 | `/tickets/<id>/`                            |
| 5  | Payments                              | Shop staff                 | `/orders/<id>/`                             |
| 6  | Customer Self-Service Booking         | Customer                   | `/portal/`                                  |
| 7  | Material Tracking                     | Shop staff                 | `/materials/`, `/orders/<id>/`              |

## Workflow 1: Customer order creation

Goal: a new customer walks into the shop, the receptionist records them and
captures their first order with the garment and its measurements.

| Step | Action                                                | Route                                       | View / template                                  |
| ---- | ----------------------------------------------------- | ------------------------------------------- | ------------------------------------------------ |
| 1    | Go to *Customers* to *Register New Customer*           | `GET /customers/new/`                        | `customer_create` to `shop/customer_form.html`    |
| 2    | Submit the form (first name, last name, phone, email) | `POST /customers/new/`                       | redirects to `/customers/<id>/`                  |
| 3    | Open *New Order* on the customer detail page          | `GET /orders/new/?customer=<id>`             | `order_create` to `shop/order_form.html`          |
| 4    | Pick due date, priority and payment option            | `POST /orders/new/`                          | sets `status='received'`, redirects to detail    |
| 5    | On the order detail, click *+ Add Garment*            | `GET /orders/<id>/items/add/`                | `orderitem_create` to `shop/orderitem_form.html`  |
| 6    | Fill in garment type, fabric, color, qty, unit price  | `POST /orders/<id>/items/add/`               | `order.recalculate_amounts()` runs automatically |
| 7    | Click *Add measurement* on a garment                       | `GET /items/<item>/measurements/add/`        | `measurement_add` to `shop/measurement_form.html` |
| 8    | Enter bust / waist / sleeve / etc.                    | `POST /items/<item>/measurements/add/`       | redirects back to the order detail              |

State at the end of Workflow 1:
* 1 `Customer` row
* 1 `CustomerOrder` row, `status='received'`
* is greater than or equal to1 `OrderItem` row(s), `item_status='pending'`
* is greater than or equal to1 `Measurement` rows per garment

## Workflow 2: Ticket creation and production follow up

Goal: the shop generates production tickets out of the order items and walks
each ticket through every production stage until completion.

### 2.A. Manager creates and assigns the ticket

| Step | Action                                              | Route                                        | View / template                                |
| ---- | --------------------------------------------------- | -------------------------------------------- | ---------------------------------------------- |
| 1    | On the order detail, click *Create ticket* on a garment | `GET /tickets/new/<item>/`                   | `ticket_create` to `shop/ticket_form.html`      |
| 2    | Pick deadline, priority, design notes               | `POST /tickets/new/<item>/`                  | side-effects:                                  |
|      |                                                     |                                              | * new `WorkTicket` (`status='open'`)           |
|      |                                                     |                                              | * initial `TicketStatusHistory` row            |
|      |                                                     |                                              | * `OrderItem.item_status='in_progress'`        |
|      |                                                     |                                              | * if order was `received`, it becomes `in_production` |
| 3    | On the ticket detail, fill the *Assign Employee* box | `POST /tickets/<id>/assign/`                | `ticket_assign`: closes the previous current assignment (if any) as `reassigned`, creates a new `TaskAssignment(assignment_status='current')`, sets ticket to `assigned` |

### 2.B. Employee updates the ticket through stages

| Step | Action                                 | Route                                                | View / template                                  |
| ---- | -------------------------------------- | ---------------------------------------------------- | ------------------------------------------------ |
| 1    | Employee logs in to the staff portal   | `POST /staff/login/`                                 | `emp_login` to `employee/login.html`              |
| 2    | Sees their queue and opens a ticket    | `GET /staff/tickets/<id>/`                           | `emp_ticket_detail` to `employee/ticket_detail.html` |
| 3    | Selects new stage and adds a comment   | `POST /staff/tickets/<id>/update-stage/`             | `emp_update_stage`:                              |
|      |                                        |                                                      | * updates `WorkTicket.current_stage`             |
|      |                                        |                                                      | * flips `status` to `in_progress` if it was `open` or `assigned` |
|      |                                        |                                                      | * appends a `TicketStatusHistory` row             |
| 4    | Marks the ticket complete              | `POST /staff/tickets/<id>/complete/`                 | `emp_complete_ticket`:                            |
|      |                                        |                                                      | * sets `WorkTicket.status='completed'`            |
|      |                                        |                                                      | * appends a final history row at the last stage    |
|      |                                        |                                                      | * if all tickets of the order item are complete, sets `OrderItem.item_status='completed'` |
|      |                                        |                                                      | * if all order items are complete, sets the order `status='ready_for_delivery'` |

The same operations are also available to the manager from the staff
dashboard via `POST /tickets/<id>/update-stage/` (`ticket_update_stage`).

## Workflow 3: Order completion and delivery

Goal: once production is done, schedule the delivery, confirm it, mark the
order as delivered.

| Step | Action                                                                   | Route                                  | View                                |
| ---- | ------------------------------------------------------------------------ | -------------------------------------- | ----------------------------------- |
| 1    | Order detail shows it is ready (`status='ready_for_delivery'`)           | `GET /orders/<id>/`                    | `order_detail`                      |
| 2    | Click *Schedule delivery*; pick method (pickup / home / courier)      | `POST /orders/<id>/delivery/new/`      | `delivery_create` , creates `Delivery` |
| 3    | When the customer picks it up, click *Confirm delivery*                | `POST /orders/<id>/delivery/confirm/`  | `delivery_confirm` , sets `Delivery.is_delivered=True`, `delivery_date=today`, order `status='delivered'`, every `OrderItem.item_status='delivered'` |

If the staff member ticks *"Mark as delivered immediately"* in step 2, the
order skips straight to `delivered`.

## Workflow 4: Quality control and damage resolution

Goal: a tailor finds a problem with a garment (rip, stain, wrong cut, …),
the ticket is automatically blocked and the manager later resolves it.

| Step | Action                                                    | Route                                         | View                                             |
| ---- | --------------------------------------------------------- | --------------------------------------------- | ------------------------------------------------ |
| 1    | On the staff ticket detail, click *Report incident*     | `POST /tickets/<ticket>/damage/`              | `damage_incident_create`: creates `DamageIncident`, sets `OrderItem.item_status='damaged'`, sets `WorkTicket.status='blocked'` |
| 2    | Manager reviews the incident, picks resolution            | `POST /incidents/<id>/resolve/`               | `damage_incident_resolve`: marks the incident resolved; if there are no more unresolved incidents on the ticket, the ticket goes back to `in_progress` |

## Workflow 5: Payments

Goal: record advances, deposits, partial payments and the final payment for
an order; keep `payment_status` synchronised.

| Step | Action                                          | Route                                         | View                                         |
| ---- | ----------------------------------------------- | --------------------------------------------- | -------------------------------------------- |
| 1    | Order detail to *Record Payment*                 | `POST /orders/<id>/payments/add/`             | `payment_add`:                               |
|      |                                                 |                                               | * creates `Payment(order=…, amount, method, stage)` |
|      |                                                 |                                               | * if `Σ(payments) is greater than or equal to order.final_amount` to `payment_status='paid'` |
|      |                                                 |                                               | * else if `Σ(payments) > 0` to `payment_status='partially_paid'` |

`Order.total_paid` and `balance` are exposed in the order detail page so the
operator always sees what is still due.

## Workflow 6: Customer self service booking

Goal: a customer registers on the public portal, places a booking, follows
the production timeline of their garment in real time.

| Step | Action                                            | Route                          | View                                                |
| ---- | ------------------------------------------------- | ------------------------------ | --------------------------------------------------- |
| 1    | Visit the public site                              | `GET /portal/`                 | `portal_home` to `portal/home.html`                  |
| 2    | Click *Start Your Order* to register               | `POST /portal/register/`       | `portal_register`: creates `auth.User` (`username=email`) and a linked `Customer`, logs the user in |
| 3    | Submit a booking (garment type, due date, …)       | `POST /portal/book/`           | `portal_book`: creates `CustomerOrder(status='received')` and one `OrderItem` |
| 4    | View the order detail / production timeline       | `GET /portal/orders/<id>/`     | `portal_order_detail` to `portal/order_detail.html` (renders `TicketStatusHistory` as a timeline + delivery banner if applicable) |
| 5    | Update profile (phone, address, preferences)      | `POST /portal/profile/`        | `portal_profile`                                    |

The customer can only see their own orders. `portal_order_detail` runs
`get_object_or_404(CustomerOrder, pk=pk, customer=customer)`, which makes
URL guessing useless.

## Workflow 7: Material tracking

Goal: maintain a catalog of fabrics, threads, buttons and accessories the
shop uses, and record exactly which materials (and how much) went into each
garment. It implements core module nine of the project brief, namely material tracking.

| Step | Action                                                | Route                                       | View / template                                  |
| ---- | ----------------------------------------------------- | ------------------------------------------- | ------------------------------------------------ |
| 1    | Browse the material catalog                            | `GET /materials/`                          | `material_list` to `shop/material_list.html` (search by name/color/supplier, filter by category) |
| 2    | Add a new material to the catalog                      | `POST /materials/new/`                     | `material_create` to redirect to `/materials/`    |
| 3    | Edit an existing material                              | `POST /materials/<id>/edit/`               | `material_edit`                                  |
| 4    | On an order's detail page, click *Add material* next to a garment | `GET /items/<item>/materials/add/` | `orderitem_material_add` to `shop/orderitem_material_form.html` |
| 5    | Pick a material, quantity and unit; optional color override and notes | `POST /items/<item>/materials/add/` | creates an `OrderItemMaterial` row; redirects to `/orders/<id>/`         |
| 6    | Remove a material from a garment                       | `POST /item-materials/<id>/remove/`        | `orderitem_material_remove`                      |

The same data is also editable in the Django Unfold admin:

* `/admin/shop/material/` , catalog rows
* `/admin/shop/orderitemmaterial/` , usage rows (with `autocomplete_fields`
  for fast picking)
* inside `OrderItem` admin, materials are an inline (`OrderItemMaterialInline`)

State at the end of Workflow 7:
* 0..N rows in `OrderItemMaterial` per `OrderItem`
* catalog rows that have been used at least once cannot be deleted (`PROTECT`)

## 5.1 Cross-cutting state-machine summary

The order's life cycle in this project is:

```
draft to received to in_production to completed to ready_for_delivery to delivered
                                  or to cancelled
```

Each garment (`OrderItem`) goes:

```
pending to in_progress to completed to delivered
            or to damaged to remake_required to in_progress
            or to cancelled
```

Each ticket goes:

```
open to assigned to in_progress to completed
                or to blocked (damage incident) to in_progress
                or to cancelled
```

These transitions are enforced by the relevant view functions
(`ticket_create`, `ticket_update_stage`, `emp_update_stage`,
`emp_complete_ticket`, `damage_incident_create`, `damage_incident_resolve`,
`delivery_create`, `delivery_confirm`).
