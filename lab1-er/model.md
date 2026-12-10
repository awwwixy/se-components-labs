# Lab 1 — ER-модель: мережа фітнес-клубів

```mermaid
erDiagram
    CLUB {
        int id PK
        string name "назва"
        string address "адреса"
    }
    TRAINER {
        int id PK
        string full_name "ім'я"
        string specialization "спеціалізація"
    }
    CLIENT {
        int id PK
        string full_name "ім'я"
        string phone "телефон"
    }
    TARIFF {
        int id PK
        int club_id FK
        string name "разовий / місячний / безлімітний"
        int duration_days "термін у днях"
        int visits_limit "необов'язково (NULL) — безлімітний тариф"
        decimal price "ціна"
    }
    SUBSCRIPTION {
        int id PK
        int client_id FK
        int tariff_id FK
        date start_date "дата початку"
        date end_date "дата кінця; зберігається: тариф може змінитися, можливе продовження"
        string status "активний / завершений / скасований"
    }
    GROUP_CLASS {
        int id PK
        int club_id FK
        int trainer_id FK
        string title "назва"
        datetime start_time "дата і час початку"
        int duration_min "тривалість у хвилинах"
        int max_people "ліміт місць"
    }
    CLASS_BOOKING {
        int id PK
        int class_id FK
        int subscription_id FK
        datetime booked_at "час запису"
        string status "активний / скасовано"
    }
    VISIT {
        int id PK
        int subscription_id FK
        int class_id FK "необов'язково (NULL) — прихід у зал без заняття"
        datetime check_in "час входу"
    }

    CLUB }|--o{ TRAINER : "працює в"
    CLUB ||--o{ TARIFF : "має"
    TARIFF ||--o{ SUBSCRIPTION : "оформлено за"
    CLIENT ||--o{ SUBSCRIPTION : "має"
    CLUB ||--o{ GROUP_CLASS : "проводить"
    TRAINER ||--o{ GROUP_CLASS : "веде"
    SUBSCRIPTION ||--o{ VISIT : "списує"
    GROUP_CLASS |o--o{ VISIT : "на заняття"
    GROUP_CLASS ||--o{ CLASS_BOOKING : "має записи"
    SUBSCRIPTION ||--o{ CLASS_BOOKING : "оформлено за"
```