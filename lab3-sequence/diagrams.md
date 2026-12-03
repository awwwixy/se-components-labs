# Lab 3 — Sequence-діаграми: UC7 check-in

## S1 Прихід у зал

```mermaid
sequenceDiagram
    actor A as Адміністратор
    participant UI as Екран рецепції
    participant CS as CheckInService
    participant SUB as SUBSCRIPTION
    participant TAR as TARIFF
    participant VIS as VISIT

    A->>UI: обрати клієнта, натиснути «Check-in»
    activate UI
    UI->>CS: checkIn(client_id)
    activate CS
    CS->>SUB: findActiveByClient(client_id)
    SUB-->>CS: subscription
    CS->>TAR: findById(subscription.tariff_id)
    TAR-->>CS: tariff
    Note over CS: status = «активний», сьогодні в межах start_date — end_date
    alt tariff.visits_limit задано
        CS->>VIS: countBySubscription(subscription_id)
        VIS-->>CS: usedVisits
        Note over CS: usedVisits < tariff.visits_limit
    else tariff.visits_limit = NULL
        Note over CS: ліміт не перевіряється
    end
    CS->>VIS: create(subscription_id, class_id = NULL, check_in = now)
    VIS-->>CS: visit
    CS-->>UI: OK(visit)
    deactivate CS
    UI-->>A: «Відвідування зафіксовано»
    deactivate UI
```

## S2 Прихід на заняття

```mermaid
sequenceDiagram
    actor A as Адміністратор
    participant UI as Екран рецепції
    participant CS as CheckInService
    participant SUB as SUBSCRIPTION
    participant TAR as TARIFF
    participant GC as GROUP_CLASS
    participant CB as CLASS_BOOKING
    participant VIS as VISIT

    A->>UI: обрати клієнта і заняття, натиснути «Check-in»
    activate UI
    UI->>CS: checkIn(client_id, class_id)
    activate CS
    CS->>SUB: findActiveByClient(client_id)
    SUB-->>CS: subscription
    CS->>TAR: findById(subscription.tariff_id)
    TAR-->>CS: tariff
    CS->>GC: findById(class_id)
    GC-->>CS: group_class
    alt group_class.club_id ≠ tariff.club_id
        CS-->>UI: відмова «Абонемент діє лише в клубі <назва>»
        UI-->>A: показати помилку
    else клуб збігається
        CS->>CB: findActive(class_id, subscription_id)
        CB-->>CS: booking або null
        alt booking знайдено (status = «активний»)
            CS->>VIS: create(subscription_id, class_id, check_in = now)
            VIS-->>CS: visit
            Note over CB: status не змінюється
            CS-->>UI: OK(visit)
            UI-->>A: «Відвідування на заняття зафіксовано»
        else booking = null
            CS-->>UI: відмова «Немає активного запису на це заняття»
            UI-->>A: показати помилку
        end
    end
    deactivate CS
    deactivate UI
```

## S3 Відмова

```mermaid
sequenceDiagram
    actor A as Адміністратор
    participant UI as Екран рецепції
    participant CS as CheckInService
    participant SUB as SUBSCRIPTION
    participant TAR as TARIFF
    participant VIS as VISIT

    A->>UI: обрати клієнта, натиснути «Check-in»
    activate UI
    UI->>CS: checkIn(client_id)
    activate CS
    CS->>SUB: findActiveByClient(client_id)
    SUB-->>CS: subscription
    CS->>TAR: findById(subscription.tariff_id)
    TAR-->>CS: tariff
    alt subscription.end_date < сьогодні
        CS-->>UI: помилка «Абонемент недійсний: термін дії минув DD.MM.YYYY»
        UI-->>A: показати помилку
    else термін діє
        CS->>VIS: countBySubscription(subscription_id)
        VIS-->>CS: usedVisits
        Note over CS: usedVisits = tariff.visits_limit
        CS-->>UI: помилка «Ліміт відвідувань вичерпано: використано N з N»
        UI-->>A: показати помилку
    end
    deactivate CS
    deactivate UI
    Note over VIS: новий VISIT не створюється
```

## S4 Купівля на рецепції

```mermaid
sequenceDiagram
    actor A as Адміністратор
    participant UI as Екран рецепції
    participant CS as CheckInService
    participant SS as SubscriptionService
    participant SUB as SUBSCRIPTION
    participant TAR as TARIFF
    participant VIS as VISIT

    A->>UI: обрати клієнта, натиснути «Check-in»
    activate UI
    UI->>CS: checkIn(client_id)
    activate CS
    CS->>SUB: findActiveByClient(client_id)
    SUB-->>CS: null
    CS-->>UI: NO_ACTIVE_SUBSCRIPTION
    deactivate CS
    UI-->>A: запропонувати оформити абонемент (UC3)
    opt клієнт згоден і адміністратор підтвердив оплату
        A->>UI: confirmPayment(tariff_id)
        UI->>SS: purchase(client_id, tariff_id)
        activate SS
        SS->>TAR: findById(tariff_id)
        TAR-->>SS: tariff
        SS->>SUB: create(client_id, tariff_id, status = «активний»)
        SUB-->>SS: subscription
        SS-->>UI: subscription
        deactivate SS
        UI->>CS: checkIn(client_id)
        activate CS
        CS->>SUB: findActiveByClient(client_id)
        SUB-->>CS: subscription
        CS->>VIS: create(subscription_id, class_id = NULL, check_in = now)
        VIS-->>CS: visit
        CS-->>UI: OK(visit)
        deactivate CS
        UI-->>A: «Абонемент оформлено, відвідування зафіксовано»
    end
    deactivate UI
```
