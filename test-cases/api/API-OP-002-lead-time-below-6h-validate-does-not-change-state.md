# API-OP-002: Validate заявки з lead time менше 6 годин не змінює її стан

**ID:** API-OP-002
**Type:** API
**Doc ref:** «03 — API Contract» «Flight requests» — `validate` «runs every gate exactly as `submit` would, in the same order, and **never changes state**». «06 — Business Rules» §1.4 `TIME_WINDOW` — «Minimum lead time: ≥ 6 hours between submission and `window_start`.» (`TSD-4` §2.1). «01 — Data Model» FlightRequest — `failing_gate` «populated only on gate-failure rejection».

## Preconditions
- Оператор залогінений (сесія оператора).
- Пілот, літак і зона такі, що гейти `PILOT`, `AIRCRAFT` і `ZONE` проходять (дані як у API-OP-001).
- Заявка цього оператора в стані `DRAFT` (`{id}`), де `window_start` настає помітно менше ніж через 6 годин від моменту запиту. Решта умов `TIME_WINDOW` дотримані (тривалість 15–240 хвилин, поза curfew, без перетину).

## Steps
1. POST `/flight-requests/{id}/validate`. Авторизація: сесія оператора. Без тіла.
2. GET `/flight-requests/{id}`. Авторизація: сесія оператора.

## Expected result
Крок 2: успішна відповідь (код успіху в «03 — API Contract» не названо; `200` за REST-конвенцією), `state` = `DRAFT`, `failing_gate` не заповнений. Статус і тіло відповіді кроку 1 не стверджуються: для збою гейта в `validate` документація не однозначна («08 — UML Diagrams», Gate Pipeline: `422` від пайплайна або `200 with per-gate results`).
