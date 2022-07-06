
```mermaid
erDiagram
    accounts {
        int id
        text name
        enum main_type
        enum sub_type
    }
    transactions {
        int id
        int account_id
        int cents
        text entity
        int category_id
    }

    categories  {
        int id
        int account_id
        int cents
        text entity
        int category_id
    }

    accounts ||--|{ transactions : "have"

    categories ||--|{ transactions : "shown"
```