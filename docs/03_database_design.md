# 3. Normalized Database Design

This document describes the **logical schema** that `shop/models.py` produces
through the Django ORM. Every entity, attribute, key and relationship listed
here corresponds 1-for-1 to a Django model and is exercised by the demo seed
data.

## 3.1 Entities (overview)

| #  | Entity                | Django model            | Purpose                                                              |
| -- | --------------------- | ----------------------- | -------------------------------------------------------------------- |
| 1  | Customer              | `Customer`              | A person who buys garments from the shop                              |
| 2  | Employee              | `Employee`              | A worker (manager, tailor, cutter, finisher, QC, receptionist)        |
| 3  | EmployeeAvailability  | `EmployeeAvailability`  | Per-day availability/leave/sickness record                            |
| 4  | ProductionStage       | `ProductionStage`       | Reference table of ordered production stages                          |
| 5  | CustomerOrder         | `CustomerOrder`         | An order placed by a customer                                         |
| 6  | OrderItem             | `OrderItem`             | A single garment (one row per garment) inside an order                |
| 7  | Measurement           | `Measurement`           | A single body / garment measurement of an order item                  |
| 8  | WorkTicket            | `WorkTicket`            | A production ticket for an order item                                 |
| 9  | TaskAssignment        | `TaskAssignment`        | Assignment of an employee to a ticket (with history)                  |
| 10 | TicketStatusHistory   | `TicketStatusHistory`   | Append-only audit log of stage changes per ticket                    |
| 11 | DamageIncident        | `DamageIncident`        | A defect / incident reported on a ticket                              |
| 12 | Payment               | `Payment`               | A single payment against an order                                     |
| 13 | Delivery              | `Delivery`              | Delivery record for an order (1:1 with order)                         |
| 14 | Material              | `Material`              | Reference catalog row for a material (fabric / thread / button / …)   |
| 15 | OrderItemMaterial     | `OrderItemMaterial`     | Bridge: which catalog material is used in which order item, & how much|
| ,  | User (Django built-in)| `auth.User`             | Authentication account, optionally linked to Customer or Employee     |

## 3.2 Attributes, keys and constraints (per entity)

For each entity, **PK** = primary key (always Django's auto `BigAutoField`),
**FK** = foreign key, **UQ** = unique constraint, **NN** = not null,
**EN** = enumeration / `choices`.

### Customer

| Attribute     | Type            | Notes                                                  |
| ------------- | --------------- | ------------------------------------------------------ |
| id            | BigAutoField    | PK                                                     |
| first_name    | CharField(100)  | NN                                                     |
| last_name     | CharField(100)  | NN                                                     |
| phone         | CharField(30)   | optional                                               |
| email         | EmailField      | optional                                               |
| address       | TextField       | optional                                               |
| notes         | TextField       | optional                                               |
| user          | OneToOneto`auth.User` | optional, used for self-service portal log-in     |
| created_at    | DateTimeField   | NN, auto                                               |

### Employee

| Attribute     | Type                         | Notes                                                |
| ------------- | ---------------------------- | ---------------------------------------------------- |
| id            | BigAutoField                 | PK                                                   |
| first_name    | CharField(100)               | NN                                                   |
| last_name     | CharField(100)               | NN                                                   |
| phone, email  | optional                     |                                                      |
| role          | CharField(30) EN             | manager / receptionist / tailor / cutter / finisher / quality_control |
| specialty     | CharField(200)               | free text                                            |
| hire_date     | DateField                    | default today                                        |
| is_active     | BooleanField                 | default True                                         |
| user          | OneToOneto`auth.User`         | optional, used for staff log-in                      |

### EmployeeAvailability

| Attribute     | Type                   | Notes                            |
| ------------- | ---------------------- | -------------------------------- |
| id            | BigAutoField           | PK                               |
| employee      | FKtoEmployee            | NN                               |
| date          | DateField              | NN                               |
| status        | CharField(20) EN       | available / unavailable / leave / sick |
| start_time    | TimeField              | optional                         |
| end_time      | TimeField              | optional                         |
| **UQ**        | (employee, date)        | one record per employee per day |

### ProductionStage

| Attribute     | Type                | Notes                                |
| ------------- | ------------------- | ------------------------------------ |
| id            | BigAutoField        | PK                                   |
| stage_name    | CharField(100)      | UQ, NN                               |
| stage_order   | PositiveInteger     | NN, lower = earlier in the pipeline  |
| description   | TextField           | optional                             |

### CustomerOrder

| Attribute             | Type                                    | Notes                                                                                  |
| --------------------- | --------------------------------------- | -------------------------------------------------------------------------------------- |
| id                    | BigAutoField                            | PK                                                                                     |
| customer              | FKtoCustomer (ON DELETE PROTECT)         | NN , cannot delete a customer that still has orders                                    |
| order_date, due_date  | DateField                               | due_date optional                                                                      |
| status                | CharField(30) EN                        | draft, received, in_production, completed, ready_for_delivery, delivered, cancelled    |
| priority              | CharField(10) EN                        | low, normal, high, urgent                                                              |
| subtotal_amount       | Decimal(10,2)                           | computed from items                                                                    |
| order_discount_type   | CharField(15) EN                        | none, percentage, fixed                                                                |
| order_discount_value  | Decimal(10,2)                           | meaning depends on type                                                                |
| final_amount          | Decimal(10,2)                           | subtotal − discount, recomputed by `recalculate_amounts()`                             |
| payment_option        | CharField(20) EN                        | full_advance, deposit_and_final, partial_payments, full_on_delivery, immediate_full     |
| payment_status        | CharField(20) EN                        | unpaid, partially_paid, paid, refunded, waived                                         |
| created_by            | FKto`auth.User` (ON DELETE SET NULL)     | nullable                                                                               |
| created_at, updated_at| DateTimeField                           | auto                                                                                   |

### OrderItem

| Attribute            | Type                       | Notes                                                  |
| -------------------- | -------------------------- | ------------------------------------------------------ |
| id                   | BigAutoField               | PK                                                     |
| order                | FKtoCustomerOrder (CASCADE) | NN , deleting the order deletes its items              |
| garment_type         | CharField(150)             | NN                                                     |
| description, fabric, color, size_label, special_instructions | optional |                                              |
| quantity             | PositiveInteger is greater than or equal to 1        | default 1                                              |
| unit_price           | Decimal(10,2)              | default 0                                              |
| item_discount        | Decimal(10,2)              | line discount                                          |
| item_status          | CharField(20) EN           | pending, in_progress, completed, damaged, remake_required, cancelled, delivered |

### Measurement

| Attribute            | Type                       | Notes                                                  |
| -------------------- | -------------------------- | ------------------------------------------------------ |
| id                   | BigAutoField               | PK                                                     |
| order_item           | FKtoOrderItem (CASCADE)     | NN                                                     |
| measurement_type     | CharField(100)             | NN , e.g. bust, waist, sleeve_length                   |
| measurement_value    | Decimal(7,2)               | NN                                                     |
| unit                 | CharField(5) EN            | cm / in / mm                                           |

### WorkTicket

| Attribute            | Type                                       | Notes                                                  |
| -------------------- | ------------------------------------------ | ------------------------------------------------------ |
| id                   | BigAutoField                               | PK                                                     |
| order_item           | FKtoOrderItem (CASCADE)                     | NN                                                     |
| current_stage        | FKtoProductionStage (PROTECT, nullable)     | nullable for newly created tickets                     |
| ticket_code          | CharField(50)                              | UQ, auto-generated `TKT-#####`                         |
| created_date, deadline | DateField                                | deadline optional                                      |
| priority             | CharField(10) EN                           | low / normal / high / urgent                           |
| status               | CharField(20) EN                           | open, assigned, in_progress, blocked, completed, cancelled |
| design_notes, observations | TextField                            | optional                                               |

### TaskAssignment

| Attribute            | Type                                  | Notes                                                  |
| -------------------- | ------------------------------------- | ------------------------------------------------------ |
| id                   | BigAutoField                          | PK                                                     |
| ticket               | FKtoWorkTicket (CASCADE)               | NN                                                     |
| employee             | FKtoEmployee (PROTECT)                 | NN                                                     |
| assigned_at          | DateTimeField                         | NN, default now                                        |
| unassigned_at        | DateTimeField                         | nullable                                               |
| assignment_status    | CharField(20) EN                      | current, reassigned, completed, cancelled              |

### TicketStatusHistory

| Attribute            | Type                                    | Notes                                                  |
| -------------------- | --------------------------------------- | ------------------------------------------------------ |
| id                   | BigAutoField                            | PK                                                     |
| ticket               | FKtoWorkTicket (CASCADE)                 | NN                                                     |
| stage                | FKtoProductionStage (PROTECT)            | NN , stage the ticket was moved to                     |
| changed_by           | FKtoEmployee (SET NULL)                  | nullable                                               |
| changed_at           | DateTimeField                           | NN, default now                                        |
| comment              | TextField                               | optional                                               |

This is the audit log: rows are inserted, never updated.

### DamageIncident

| Attribute            | Type                                  | Notes                                                  |
| -------------------- | ------------------------------------- | ------------------------------------------------------ |
| id                   | BigAutoField                          | PK                                                     |
| ticket               | FKtoWorkTicket (CASCADE)               | NN                                                     |
| order_item           | FKtoOrderItem (CASCADE)                | NN , denormalised for fast queries; consistent with the ticket |
| reported_by          | FKtoEmployee (SET NULL)                | optional                                               |
| incident_date        | DateField                             | default today                                          |
| incident_type        | CharField(25) EN                      | ripped / stained / wrong_cut / wrong_measurement / lost_item / other |
| severity             | CharField(10) EN                      | minor / moderate / severe                              |
| resolution_action    | CharField(15) EN                      | repair / remake / discount / cancel_item / pending     |
| internal_cost, discount_applied | Decimal(10,2)              |                                                        |
| is_resolved          | BooleanField                          | default False                                          |

### Payment

| Attribute            | Type                                   | Notes                                                  |
| -------------------- | -------------------------------------- | ------------------------------------------------------ |
| id                   | BigAutoField                           | PK                                                     |
| order                | FKtoCustomerOrder (CASCADE)             | NN                                                     |
| payment_date         | DateField                              | default today                                          |
| amount               | Decimal(10,2) is greater than or equal to 0.01                   | NN                                                     |
| payment_method       | CharField(20) EN                       | cash / card / bank_transfer / mobile_payment           |
| payment_stage        | CharField(10) EN                       | advance / deposit / partial / final                    |
| reference_code       | CharField(100)                         | optional                                               |
| recorded_by          | FKto`auth.User` (SET NULL)              | optional                                               |

### Delivery

| Attribute            | Type                                                           | Notes                                                  |
| -------------------- | -------------------------------------------------------------- | ------------------------------------------------------ |
| id                   | BigAutoField                                                   | PK                                                     |
| order                | OneToOneFieldtoCustomerOrder (CASCADE)                          | NN, **UQ** , one delivery per order                    |
| delivery_date        | DateField                                                      | default today                                          |
| delivery_method      | CharField(20) EN                                               | pickup / home_delivery / courier                       |
| received_by          | CharField(200)                                                 | optional                                               |
| comments             | TextField                                                      | optional                                               |
| is_delivered         | BooleanField                                                   | default False                                          |

### Material

Reference catalog of materials (fabric, thread, buttons, lining, …) used in
the production of garments. Implements **PDF Core Module #9 , Material
Tracking (mandatory)**.

| Attribute            | Type                                  | Notes                                                  |
| -------------------- | ------------------------------------- | ------------------------------------------------------ |
| id                   | BigAutoField                          | PK                                                     |
| name                 | CharField(150)                        | NN                                                     |
| category             | CharField(20) EN                      | fabric / thread / button / lining / zipper / trim / accessory / other |
| color                | CharField(100)                        | optional                                               |
| default_unit         | CharField(10) EN                      | m / cm / yd / units / roll / spool / kg                |
| supplier             | CharField(200)                        | optional                                               |
| unit_cost            | Decimal(10,2)                         | indicative cost per default unit                       |
| notes                | TextField                             | optional                                               |
| is_active            | BooleanField                          | default True                                           |
| created_at           | DateTimeField                         |                                                        |
| **uniqueness**       | `unique_together = (name, color)`     | the same fabric in two colors is two rows             |

### OrderItemMaterial

How much of a given `Material` is consumed by a specific `OrderItem`.
Implements the *“materials used per garment, quantity tracking, color and
notes”* requirement.

| Attribute            | Type                                  | Notes                                                  |
| -------------------- | ------------------------------------- | ------------------------------------------------------ |
| id                   | BigAutoField                          | PK                                                     |
| order_item           | FKtoOrderItem (CASCADE)                | NN                                                     |
| material             | FKtoMaterial (PROTECT)                 | NN , keeps history if catalog row deleted             |
| quantity             | Decimal(10,2) is greater than or equal to 0.01                  | NN                                                     |
| unit                 | CharField(10) EN                      | overrides material's `default_unit` for this garment   |
| color_override       | CharField(100)                        | optional , for shop variants of the same fabric        |
| notes                | TextField                             | optional                                               |
| created_at           | DateTimeField                         |                                                        |

## 3.3 Cardinalities

| Relationship                               | Cardinality | Implementation                                  |
| ------------------------------------------ | ----------- | ----------------------------------------------- |
| Customer to CustomerOrder                   | 1 : N       | `Customer.orders`                                |
| CustomerOrder to OrderItem                  | 1 : N       | `CustomerOrder.items`                            |
| OrderItem to Measurement                    | 1 : N       | `OrderItem.measurements`                         |
| OrderItem to WorkTicket                     | 1 : N       | `OrderItem.tickets`                              |
| WorkTicket to ProductionStage               | N : 1       | `WorkTicket.current_stage`                       |
| WorkTicket to TaskAssignment                | 1 : N       | `WorkTicket.assignments`                         |
| Employee to TaskAssignment                  | 1 : N       | `Employee.task_assignments`                      |
| WorkTicket to TicketStatusHistory           | 1 : N       | `WorkTicket.status_history`                      |
| ProductionStage to TicketStatusHistory      | 1 : N       | `ProductionStage.history_records`                |
| Employee to TicketStatusHistory             | 1 : N       | `Employee.status_changes`                        |
| WorkTicket to DamageIncident                | 1 : N       | `WorkTicket.damage_incidents`                    |
| OrderItem to DamageIncident                 | 1 : N       | `OrderItem.damage_incidents`                     |
| CustomerOrder to Payment                    | 1 : N       | `CustomerOrder.payments`                         |
| **CustomerOrder ↔ Delivery**               | **1 : 1**   | `CustomerOrder.delivery` (`OneToOneField`)       |
| Customer ↔ User                            | 0..1 : 0..1 | `Customer.user`                                  |
| Employee ↔ User                            | 0..1 : 0..1 | `Employee.user`                                  |
| Employee to EmployeeAvailability            | 1 : N       | unique on (employee, date)                       |
| **OrderItem to OrderItemMaterial**          | **1 : N**   | `OrderItem.materials_used`                       |
| **Material to OrderItemMaterial**           | **1 : N**   | `Material.usage_records`                         |

## 3.4 Normalisation decisions

The schema is in **3rd Normal Form (3NF)**.

* **1NF** , every column is atomic, no repeating groups. Multi-valued
  attributes (multiple measurements of one garment, multiple tickets of one
  garment, multiple payments per order, multiple stage changes per ticket) are
  modelled as separate child tables.
* **2NF** , every table has a single-column surrogate `id` PK; every other
  column depends on this PK. Where a natural composite uniqueness is required
  (e.g. only one availability record per employee per day), it is enforced
  with `unique_together = ('employee', 'date')`.
* **3NF** , there are no transitive dependencies. For example, customer
  contact details live only on `Customer`. The `CustomerOrder` does **not**
  duplicate them. The `WorkTicket` does **not** copy garment fields; it links
  to `OrderItem`. The `TicketStatusHistory.stage` is a foreign key to the
  reference table `ProductionStage` rather than a denormalised string.

### Pragmatic exception (deliberate, not a violation of 3NF)

`DamageIncident` carries **both** `ticket` and `order_item` foreign keys.
`order_item` is functionally derivable from `ticket.order_item`, but the
column is kept because:

1. it makes "all incidents for this order item" a single-FK query, with no
   join, which is what the customer/staff pages need;
2. it lets us keep the `order_item` reference even if a ticket is later
   re-pointed to a different item or merged.

The view layer (`damage_incident_create`) keeps the two values in sync.

## 3.5 Index / performance considerations

* All FKs are indexed automatically by Django.
* `CharField` enumerations have a small alphabet; PostgreSQL/SQLite handle
  them with btree indexes via `db_index` whenever Django's admin or filters
  introduce filtering.
* Hot paths (`WorkTicket.ticket_code`, `Customer.email`, `User.username`) are
  unique and therefore indexed.
* `ordering` Meta options on every model produce default queries that match
  the views.
