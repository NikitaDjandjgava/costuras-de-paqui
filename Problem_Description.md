# Problem Description

> The full submission documents live in [`docs/`](./docs/):
>
> 1. [Problem Description](./docs/01_problem_description.md)
> 2. [Requirements Description](./docs/02_requirements_description.md)
> 3. [Normalized Database Design](./docs/03_database_design.md)
> 4. [Entity-Relationship Diagram (ERD)](./docs/04_erd.md)
> 5. [Workflow Documentation](./docs/05_workflows.md)
> 6. [Change Log of this iteration](./docs/06_changelog.md)
>
> Setup and run instructions: [`README.md`](./README.md) and
> [`SETUP.md`](./SETUP.md).

## Quick summary

"Costuras de Paqui" — a small bespoke sewing shop trading as **StitchPro** in
the application — needs a single relational system to manage its daily
operations end to end:

- registering customers and storing their preferences and history;
- recording orders (date, due date, priority, payment option) with one or
  more garments per order;
- capturing measurements per garment;
- generating production tickets per garment, walking each ticket through
  ordered production stages (Order Received → Design Confirmed → Cutting →
  Sewing → Finishing → Quality Check → Ready for Delivery → Delivered);
- assigning tickets to employees;
- auditing every stage transition;
- handling damage / rework incidents;
- recording payments and reconciling them against the order total;
- scheduling and confirming deliveries;
- monitoring overdue, in-progress, and completed work for managers, employees
  and customers.

The system is implemented with **Django**, the **Django ORM**, **Django Unfold**
for the admin experience, and a **PostgreSQL** (or SQLite-fallback) relational
database. See `docs/01_problem_description.md` for the full description.
