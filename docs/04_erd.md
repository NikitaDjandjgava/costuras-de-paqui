# 4. Entity-Relationship Diagram

This ERD is a Mermaid `erDiagram` so it renders directly in GitHub, GitLab,
VS Code Markdown preview, Cursor and any modern Markdown viewer. It mirrors
exactly the schema implemented by `shop/models.py` and the migrations under
`shop/migrations/`.

> Cardinality notation used: `||--o{` = one-to-many,
> `||--||` = exactly one-to-one, `}o..o{` = optional N-to-N (not used here).

```mermaid
erDiagram
    USER ||--o| CUSTOMER             : "logs in as (optional)"
    USER ||--o| EMPLOYEE              : "logs in as (optional)"
    USER ||--o{ CUSTOMER_ORDER        : "created_by"
    USER ||--o{ PAYMENT               : "recorded_by"

    CUSTOMER ||--o{ CUSTOMER_ORDER    : "places"

    CUSTOMER_ORDER ||--o{ ORDER_ITEM  : "contains"
    CUSTOMER_ORDER ||--o{ PAYMENT     : "receives"
    CUSTOMER_ORDER ||--|| DELIVERY    : "is delivered via"

    ORDER_ITEM ||--o{ MEASUREMENT     : "has"
    ORDER_ITEM ||--o{ WORK_TICKET     : "produces"
    ORDER_ITEM ||--o{ DAMAGE_INCIDENT : "may suffer"

    WORK_TICKET }o--|| PRODUCTION_STAGE      : "current_stage"
    WORK_TICKET ||--o{ TASK_ASSIGNMENT       : "assigned via"
    WORK_TICKET ||--o{ TICKET_STATUS_HISTORY : "audited by"
    WORK_TICKET ||--o{ DAMAGE_INCIDENT       : "reported on"

    EMPLOYEE ||--o{ TASK_ASSIGNMENT          : "is assigned via"
    EMPLOYEE ||--o{ TICKET_STATUS_HISTORY    : "changed by"
    EMPLOYEE ||--o{ DAMAGE_INCIDENT          : "reported by"
    EMPLOYEE ||--o{ EMPLOYEE_AVAILABILITY    : "has slot"

    PRODUCTION_STAGE ||--o{ TICKET_STATUS_HISTORY : "is reached at"

    ORDER_ITEM ||--o{ ORDER_ITEM_MATERIAL    : "uses"
    MATERIAL   ||--o{ ORDER_ITEM_MATERIAL    : "consumed in"

    CUSTOMER {
        bigint    id PK
        string    first_name
        string    last_name
        string    phone
        string    email
        text      address
        text      notes
        bigint    user_id FK "OneToOne auth.User"
        datetime  created_at
    }

    EMPLOYEE {
        bigint    id PK
        string    first_name
        string    last_name
        string    phone
        string    email
        string    role        "manager|tailor|cutter|finisher|qc|receptionist"
        string    specialty
        date      hire_date
        boolean   is_active
        bigint    user_id FK "OneToOne auth.User"
    }

    EMPLOYEE_AVAILABILITY {
        bigint    id PK
        bigint    employee_id FK
        date      date
        string    status      "available|unavailable|leave|sick"
        time      start_time
        time      end_time
        text      notes
    }

    PRODUCTION_STAGE {
        bigint    id PK
        string    stage_name UK
        int       stage_order
        text      description
    }

    CUSTOMER_ORDER {
        bigint    id PK
        bigint    customer_id FK
        bigint    created_by_id FK "auth.User, nullable"
        date      order_date
        date      due_date
        string    status               "draft|received|in_production|completed|ready_for_delivery|delivered|cancelled"
        string    priority             "low|normal|high|urgent"
        decimal   subtotal_amount
        string    order_discount_type
        decimal   order_discount_value
        decimal   final_amount
        string    payment_option
        string    payment_status
        text      notes
        datetime  created_at
        datetime  updated_at
    }

    ORDER_ITEM {
        bigint    id PK
        bigint    order_id FK
        string    garment_type
        text      description
        string    fabric
        string    color
        string    size_label
        int       quantity
        decimal   unit_price
        decimal   item_discount
        string    item_status         "pending|in_progress|completed|damaged|remake_required|cancelled|delivered"
        text      special_instructions
        datetime  created_at
    }

    MEASUREMENT {
        bigint    id PK
        bigint    order_item_id FK
        string    measurement_type
        decimal   measurement_value
        string    unit "cm|in|mm"
        text      notes
    }

    WORK_TICKET {
        bigint    id PK
        bigint    order_item_id FK
        bigint    current_stage_id FK
        string    ticket_code UK "TKT-#####"
        date      created_date
        date      deadline
        string    priority "low|normal|high|urgent"
        string    status   "open|assigned|in_progress|blocked|completed|cancelled"
        text      design_notes
        text      observations
        datetime  created_at
        datetime  updated_at
    }

    TASK_ASSIGNMENT {
        bigint    id PK
        bigint    ticket_id FK
        bigint    employee_id FK
        datetime  assigned_at
        datetime  unassigned_at
        string    assignment_status "current|reassigned|completed|cancelled"
        text      notes
    }

    TICKET_STATUS_HISTORY {
        bigint    id PK
        bigint    ticket_id FK
        bigint    stage_id FK
        bigint    changed_by_id FK "Employee, nullable"
        datetime  changed_at
        text      comment
    }

    DAMAGE_INCIDENT {
        bigint    id PK
        bigint    ticket_id FK
        bigint    order_item_id FK
        bigint    reported_by_id FK "Employee, nullable"
        date      incident_date
        string    incident_type "ripped|stained|wrong_cut|wrong_measurement|lost_item|other"
        text      description
        string    severity "minor|moderate|severe"
        string    resolution_action "repair|remake|discount|cancel_item|pending"
        decimal   internal_cost
        decimal   discount_applied
        boolean   is_resolved
        datetime  created_at
    }

    PAYMENT {
        bigint    id PK
        bigint    order_id FK
        bigint    recorded_by_id FK "auth.User, nullable"
        date      payment_date
        decimal   amount
        string    payment_method "cash|card|bank_transfer|mobile_payment"
        string    payment_stage  "advance|deposit|partial|final"
        string    reference_code
        text      notes
        datetime  created_at
    }

    DELIVERY {
        bigint    id PK
        bigint    order_id FK,UK "OneToOne CustomerOrder"
        date      delivery_date
        string    delivery_method "pickup|home_delivery|courier"
        string    received_by
        text      comments
        boolean   is_delivered
        datetime  created_at
    }

    MATERIAL {
        bigint    id PK
        string    name
        string    category "fabric|thread|button|lining|zipper|trim|accessory|other"
        string    color
        string    default_unit "m|cm|yd|units|roll|spool|kg"
        string    supplier
        decimal   unit_cost
        text      notes
        boolean   is_active
        datetime  created_at
    }

    ORDER_ITEM_MATERIAL {
        bigint    id PK
        bigint    order_item_id FK
        bigint    material_id FK
        decimal   quantity
        string    unit
        string    color_override
        text      notes
        datetime  created_at
    }

    USER {
        bigint    id PK
        string    username UK
        string    email
        boolean   is_staff
        boolean   is_superuser
    }
```

## 4.1 Reading the diagram

- A **Customer** can place 0..N **CustomerOrders**, but every order must have
  exactly one customer (the FK is `on_delete=PROTECT` so a customer with
  orders cannot be deleted).
- An **Order** can hold 0..N **OrderItems** (garments). Each garment belongs
  to exactly one order; if the order is deleted, the garments cascade.
- An **OrderItem** can have 0..N **Measurements** and 0..N **WorkTickets**.
- A **WorkTicket** has at most one *current* `ProductionStage` (the live
  status), and 0..N rows in `TicketStatusHistory` recording every previous
  transition. The append-only history is what makes status changes auditable.
- A **WorkTicket** has 0..N `TaskAssignment` rows; only one of them at a time
  has `assignment_status='current'` (the application enforces that — when a
  new assignment is created, the previous current one is flipped to
  `reassigned`).
- A **CustomerOrder** has 0..1 **Delivery** (`OneToOneField`) and 0..N
  **Payments**.
- The **Customer** and **Employee** tables can each link, optionally, to one
  `auth.User` so that the customer-portal and the employee-portal can
  authenticate them.
- An **OrderItem** can list 0..N materials it consumes via
  **OrderItemMaterial** rows. Each row references a single `Material` from
  the catalog and stores the quantity, the unit and an optional color
  override. Materials are referenced with `on_delete=PROTECT` so a catalog
  entry that has been used on a real garment cannot be silently deleted.
