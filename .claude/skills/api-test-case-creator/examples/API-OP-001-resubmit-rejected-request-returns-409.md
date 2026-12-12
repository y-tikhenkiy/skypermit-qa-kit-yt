# API-OP-001: Повторний submit відхиленої заявки повертає 409

**ID:** API-OP-001
**Type:** API
**Doc ref:** «02 — State Machine» «Request Lifecycle» — «Every other pair — e.g. `REJECTED`→anything, `CANCELLED`→anything, `COMPLETED`→anything, or re-submitting something already `UNDER_REVIEW` — is illegal and returns `409`.»; «03 — API Contract» «Error semantics» — «`409` means the request cannot be attempted at all (wrong state, scheduling conflict)»

## Preconditions
- Оператор залогінений (сесія оператора), є пілот і літак цього оператора.
- Дані заявки порушують будь-який гейт, щоб перший `submit` завершився `REJECTED` (конкретне порушення береться з «06 — Business Rules»).

## Steps
1. POST `/flight-requests`. Авторизація: сесія оператора. Тіло: заявка за передумовами. Запам'ятати `id`.
2. POST `/flight-requests/{id}/submit`. Авторизація: сесія оператора. Без тіла.
3. GET `/flight-requests/{id}`. Авторизація: сесія оператора.
4. POST `/flight-requests/{id}/submit`. Авторизація: сесія оператора. Без тіла.

## Expected result
Крок 2: `422` із тілом `failing_gate`, `rule_reference`, `message`. Крок 3: `200`, `state` = `REJECTED`. Крок 4: `409`.
