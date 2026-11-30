# MarketLane ER diagram

```mermaid
erDiagram

    CUSTOMERS ||--o{ ORDERS : places
    WAREHOUSES ||--o{ ORDERS : fulfils
    WAREHOUSES ||--o{ CUSTOMERS : serves
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : appears_in
    ORDERS ||--|| DELIVERIES : has
    CUSTOMERS ||--o{ APP_SESSIONS : uses
    CUSTOMERS ||--o{ SUPPORT_TICKETS : opens
    ORDERS ||--o{ SUPPORT_TICKETS : relates_to
    CUSTOMERS ||--o{ CUSTOMER_FEEDBACK : submits
    ORDERS ||--o| CUSTOMER_FEEDBACK : receives
    CUSTOMERS ||--o{ SERVICE_OUTREACH : receives
```
