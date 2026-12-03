# Lab 2 — Use Case діаграма: мережа фітнес-клубів

```mermaid
flowchart LR
    User["«actor»<br/>Користувач"]
    Client["«actor»<br/>Клієнт"]
    Admin["«actor»<br/>Адміністратор клубу"]
    Trainer["«actor»<br/>Тренер"]

    Client -->|узагальнення| User
    Admin -->|узагальнення| User
    Trainer -->|узагальнення| User

    subgraph SYS["Система мережі фітнес-клубів"]
        UC1(["UC1 Переглянути розклад групових занять"])
        UC2(["UC2 Зареєструватися в системі"])
        UC3(["UC3 Купити абонемент"])
        UC4(["UC4 Записатися на групове заняття"])
        UC5(["UC5 Скасувати запис на заняття"])
        UC6(["UC6 Переглянути залишок відвідувань"])
        UC7(["UC7 Зафіксувати відвідування клубу"])
        UC8(["UC8 Переглянути список записаних"])
    end

    User --- UC1
    Client --- UC2
    Client --- UC3
    Client --- UC4
    Client --- UC5
    Client --- UC6
    Admin -. вторинний .- UC3
    Admin --- UC7
    Trainer --- UC8

    UC4 -.->|«include»| UC1
    UC3 -.->|«extend»| UC7
```