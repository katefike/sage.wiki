```mermaid
    equine {
        int id
        text name
        int breed_id
    }

    breed {
        int id
        text name
    }

    equine }|--|| breed : "is"

    class_entry }|--|| equine : "shown"
```

```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
```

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