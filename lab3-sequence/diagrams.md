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
    UI->>CS: checkIn(clientId)
    activate CS
    CS->>SUB: findActiveByClient(clientId)
    SUB-->>CS: subscription
    CS->>TAR: findById(subscription.tariffId)
    TAR-->>CS: tariff
    Note over CS: status = «активний», сьогодні в межах start_date — end_date
    alt tariff.visitsLimit задано
        CS->>VIS: countBySubscription(subscriptionId)
        VIS-->>CS: usedVisits
        Note over CS: usedVisits < visitsLimit
    else tariff.visitsLimit = NULL
        Note over CS: ліміт не перевіряється
    end
    CS->>VIS: create(subscriptionId, classId = NULL, checkIn = now)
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
    UI->>CS: checkIn(clientId, classId)
    activate CS
    CS->>SUB: findActiveByClient(clientId)
    SUB-->>CS: subscription
    CS->>TAR: findById(subscription.tariffId)
    TAR-->>CS: tariff
    CS->>GC: findById(classId)
    GC-->>CS: groupClass
    alt groupClass.clubId = tariff.clubId
        CS->>CB: findActive(classId, subscriptionId)
        CB-->>CS: booking (status = «активний»)
        CS->>VIS: create(subscriptionId, classId, checkIn = now)
        VIS-->>CS: visit
        Note over CB: status не змінюється
        CS-->>UI: OK(visit)
        UI-->>A: «Відвідування на заняття зафіксовано»
    else groupClass.clubId ≠ tariff.clubId
        CS-->>UI: відмова: заняття в іншому клубі (R5)
        UI-->>A: показати помилку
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
    UI->>CS: checkIn(clientId)
    activate CS
    CS->>SUB: findActiveByClient(clientId)
    SUB-->>CS: subscription
    CS->>TAR: findById(subscription.tariffId)
    TAR-->>CS: tariff
    alt subscription.endDate < сьогодні
        CS-->>UI: помилка «Абонемент недійсний: термін дії минув DD.MM.YYYY»
        UI-->>A: показати помилку
    else термін діє
        CS->>VIS: countBySubscription(subscriptionId)
        VIS-->>CS: usedVisits
        Note over CS: usedVisits = tariff.visitsLimit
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
    UI->>CS: checkIn(clientId)
    activate CS
    CS->>SUB: findActiveByClient(clientId)
    SUB-->>CS: null
    CS-->>UI: NO_ACTIVE_SUBSCRIPTION
    deactivate CS
    UI-->>A: запропонувати оформити абонемент (UC3)
    opt клієнт згоден і адміністратор підтвердив оплату
        A->>UI: confirmPayment(tariffId)
        UI->>SS: purchase(clientId, tariffId)
        activate SS
        SS->>TAR: findById(tariffId)
        TAR-->>SS: tariff
        SS->>SUB: create(clientId, tariffId, status = «активний»)
        SUB-->>SS: subscription
        SS-->>UI: subscription
        deactivate SS
        UI->>CS: checkIn(clientId)
        activate CS
        CS->>SUB: findActiveByClient(clientId)
        SUB-->>CS: subscription
        CS->>VIS: create(subscriptionId, classId = NULL, checkIn = now)
        VIS-->>CS: visit
        CS-->>UI: OK(visit)
        deactivate CS
        UI-->>A: «Абонемент оформлено, відвідування зафіксовано»
    end
    deactivate UI
```
