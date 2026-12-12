# API-OP-007: Validate заявки з lead time на хвилину більше за 6 годин повертає 200 і не змінює її стан

**ID:** API-OP-007
**Type:** API
**Doc ref:** «06 — Business Rules» §1.4 `TIME_WINDOW` — «Minimum lead time: ≥ 6 hours between submission and `window_start`.» (`TSD-4` §2.1). «03 — API Contract» «Flight requests» — `validate` «**never changes state**». «08 — UML Diagrams» Gate Pipeline — validate: «200 with per-gate results (no state change)» (довідкове джерело, у 03 відповідь `validate` не описана).

## Preconditions
- Оператор залогінений (сесія оператора). Дані профілю валідні, `email` і `national_id` унікальні й згенеровані під час прогону.
- Зона без curfew (у «06 — Business Rules» §4 це `DNI-OPN-1` або `KHR-OPN-4`), щоб результат не залежав від поточного часу доби. Клас `OPEN`, `required_authorisation_level` = `L1`, `active` = так, тож гейти `PILOT`, `AIRCRAFT` і `ZONE` проходять: пілот цього оператора з чинним сертифікатом на `window_start`, літак цього оператора з будь-якою ваговою категорією `C0`–`C3`, `requested_altitude_metres` не вище `ceiling_metres` зони.
- Решта умов `TIME_WINDOW` дотримані: `window_end` задається як `window_start` плюс тривалість із середини діапазону 15–240 хвилин, перетину з іншими `APPROVED`/`UNDER_REVIEW` заявками цього літака немає.

## Steps
1. POST `/flight-requests`. Авторизація: сесія оператора. Тіло: `pilot_id`, `aircraft_id`, `zone_code` з передумов, `window_start` = момент надсилання цього запиту (UTC) + 6 год 01 хв (обчислюється безпосередньо перед запитом, без фіксованих дат), `window_end` за передумовою, `requested_altitude_metres` і `flight_purpose` валідні. Запам'ятати `id` заявки.
2. POST `/flight-requests/{id}/validate`. Авторизація: сесія оператора. Без тіла. Надіслати одразу після кроку 1: запас до межі лише 1 хвилина.
3. GET `/flight-requests/{id}`. Авторизація: сесія оператора.

## Expected result
Крок 2: `200` (форма тіла не стверджується: у документації вона описана лише як «per-gate results»). Крок 3: успішна відповідь (код успіху в «03 — API Contract» не названо; `200` за REST-конвенцією), `state` = `DRAFT`.
