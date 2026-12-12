# API-OP-009: Submit заявки з lead time значно менше за 6 годин повертає 422 TIME_WINDOW, заявка стає REJECTED із заповненими failing_gate і rejection_reason

**ID:** API-OP-009
**Type:** API
**Doc ref:** «06 — Business Rules» §1.4 `TIME_WINDOW` — «Minimum lead time: ≥ 6 hours between submission and `window_start`.» (`TSD-4` §2.1); §6 — `TIME_WINDOW` · Lead time too short · `TSD-4 §2.1`. «03 — API Contract» «The `422` body» — «Every `422` names the gate that failed and cites the rule that governed the decision». «02 — State Machine» — `SUBMITTED` (gates fail, automatic) → `REJECTED`: «`failing_gate`/`rejection_reason` populated». «01 — Data Model» FlightRequest — `rejection_reason` «populated only on rejection», `failing_gate` «populated only on gate-failure rejection».

## Preconditions
- Оператор залогінений (сесія оператора). Дані профілю валідні, `email` і `national_id` унікальні й згенеровані під час прогону.
- Зона без curfew (у «06 — Business Rules» §4 це `DNI-OPN-1` або `KHR-OPN-4`), щоб результат не залежав від поточного часу доби. Клас `OPEN`, `required_authorisation_level` = `L1`, `active` = так, тож гейти `PILOT`, `AIRCRAFT` і `ZONE` проходять: пілот цього оператора з чинним сертифікатом на `window_start`, літак цього оператора з будь-якою ваговою категорією `C0`–`C3`, `requested_altitude_metres` не вище `ceiling_metres` зони.
- Решта умов `TIME_WINDOW` дотримані: `window_end` задається як `window_start` плюс тривалість із середини діапазону 15–240 хвилин, перетину з іншими `APPROVED`/`UNDER_REVIEW` заявками цього літака немає.

## Steps
1. POST `/flight-requests`. Авторизація: сесія оператора. Тіло: `pilot_id`, `aircraft_id`, `zone_code` з передумов, `window_start` = момент надсилання цього запиту (UTC) + 2 год (обчислюється безпосередньо перед запитом, без фіксованих дат), `window_end` за передумовою, `requested_altitude_metres` і `flight_purpose` валідні. Запам'ятати `id` заявки.
2. POST `/flight-requests/{id}/submit`. Авторизація: сесія оператора. Без тіла.
3. GET `/flight-requests/{id}`. Авторизація: сесія оператора.

## Expected result
Крок 2: `422` із тілом `failing_gate: "TIME_WINDOW"`, `rule_reference: "TSD-4 §2.1"`, `message` непорожній і специфічний для порушення. Крок 3: успішна відповідь (код успіху в «03 — API Contract» не названо; `200` за REST-конвенцією), `state` = `REJECTED`, `failing_gate` = `TIME_WINDOW`, `rule_reference` = `TSD-4 §2.1`, `rejection_reason` непорожній.
