# 1. Problem Description

## 1.1 Context

"Costuras de Paqui" is a small bespoke sewing shop ("StitchPro" in the application
branding) that produces custom garments , wedding gowns, suits, blouses, evening
wear, alterations and similar pieces. Each garment goes through a sequence of manual
production stages (cutting, sewing, finishing, quality check, …) and is built to the
specific measurements of an individual customer.

Until now the shop has been tracking orders, fittings, deadlines and payments on
paper, in spreadsheets and through informal chat with employees. As the volume
of orders has grown this manual approach has produced a number of recurring
problems:

* orders missed their due date because no one had a single overview of what was
  late;
* garments were re-sewn or re-cut because measurements were misplaced;
* it was hard to know who was currently working on what;
* the customer had no visibility on whether their garment was being cut, sewn
  or already finished;
* payments and deliveries had to be reconciled by hand at the end of the month.

## 1.2 Problem statement

The shop needs a single relational system that supports the **entire life cycle**
of a garment, from the moment a customer places a request to the moment the
finished item is delivered, while keeping a permanent and auditable record of
every relevant step and entity (customer, order, item, ticket, stage, employee,
incident, payment, delivery).

The system must be:

* **central** , one source of truth, instead of several spreadsheets;
* **role-aware** , the manager, the employees and the end customer each see what
  is relevant to them and nothing more;
* **traceable** , every change of stage of a production ticket is stored as a
  history record, so the shop can reconstruct what happened to a garment;
* **operational** , pending, in-production, overdue, completed and delivered
  orders must be visible at a glance.

## 1.3 Scope

The system covers, end-to-end:

1. **Customer management** , registration of new customers (via staff or via
   public self-registration), contact details, preferences/notes and full order
   history per customer.
2. **Order management** , creation of orders, association with a customer, due
   date, priority, payment option, status, financial totals (subtotal,
   discount, final amount).
3. **Garment / order item management** , every order can hold one or more
   garments, each with garment type, fabric, color, size, quantity, unit price,
   line discount and a per-item production status.
4. **Measurement records** , one or more measurements (bust, waist, sleeve, …)
   linked to each garment.
5. **Production tickets** , every garment generates one or more work tickets;
   each ticket carries its current production stage, status (open / assigned /
   in progress / blocked / completed / cancelled), priority, deadline and
   design notes.
6. **Production stages** , a configurable, ordered list (Order Received,
   Design Confirmed, Cutting, Sewing, Finishing, Quality Check, Ready for
   Delivery, Delivered).
7. **Task assignment** , tickets are assigned to employees with role
   information; reassignments are kept as historical records.
8. **Stage history** , every stage change of a ticket is appended to a history
   table (who changed it, when, comment).
9. **Damage / incident tracking** , when a garment is ripped, stained, cut
   wrong, etc., a damage incident is created against a ticket; the ticket is
   automatically blocked until the incident is resolved.
10. **Payments** , partial, deposit, advance and final payments are recorded per
    order; payment status of the order is recomputed.
11. **Deliveries** , one delivery record per order, with method, date, person
    who received and delivery confirmation.
12. **Reporting & monitoring** , dashboards and report views with pending,
    in-production, overdue and completed counts, plus production pipeline
    distribution and revenue summary.

## 1.4 Out of scope

* automatic invoicing / accounting export;
* inventory of fabric rolls and supplier purchasing;
* automated SMS/email notifications;
* real-time push updates.

These can be added later as additional modules, but they are **not** required
for this project.

## 1.5 Intended users

| User                | Where they enter the system                | What they can do                                                                                                              |
| ------------------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| **Owner / Manager** | `/admin/` (Django Unfold) and `/dashboard/` | full CRUD on every entity, dashboards, reports, financial overview                                                            |
| **Shop staff**      | `/dashboard/`                               | manages customers, orders, items, measurements, tickets, payments, deliveries through curated views                            |
| **Employee**        | `/staff/login/`                             | sees the tickets assigned to them, updates production stage, marks completion                                                 |
| **Customer**        | `/portal/` (public)                        | self-registration, places a booking, follows the status of their own garments through the production timeline, sees deliveries |

The relational database is therefore central to the project: it stores every
entity (customer, order, item, measurement, ticket, stage, history, employee,
assignment, damage incident, payment, delivery) and the relationships between
them, and it is what every screen above queries through the Django ORM.
