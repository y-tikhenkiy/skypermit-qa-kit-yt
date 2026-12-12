# API-OP-008: Validate заявки з lead time 6 годин 30 хвилин не відхиляється гейтом TIME_WINDOW і не змінює її стан

**ID:** API-OP-008
**Type:** API
**Doc ref:** «06 — Business Rules» §1.4 `TIME_WINDOW` — «Minimum lead time: ≥ 6 hours between submission and `window_start`.» (`TSD-4` §2.1). «03 — API Contract» «Flight requests» — `validate` «runs every gate exactly as `submit` would, in the same order, and **never changes state**».

## Preconditions
- Оператор залогінений (сесія оператора). Дані профілю валідні, `email` і `national_id` унікальні й згенеровані під час прогону.
- Зона без curfew (у «06 — Business Rules» §4 це `DNI-OPN-1` або `KHR-OPN-4`), щоб результат не залежав від поточного часу доби. Клас `OPEN`, `required_authorisation_level` = `L1`, `active` = так, тож гейти `PILOT`, `AIRCRAFT` і `ZONE` проходять: пілот цього оператора з чинним сертифікатом на `window_start`, літак цього оператора з будь-якою ваговою категорією `C0`–`C3`, `requested_altitude_metres` не вище `ceiling_metres` зони.
- Решта умов `TIME_WINDOW` дотримані: `window_end` задається як `window_start` плюс тривалість із середини діапазону 15–240 хвилин, перетину з іншими `APPROVED`/`UNDER_REVIEW` заявками цього літака немає.

## Steps
1. POST `/flight-requests`. Авторизація: сесія оператора. Тіло: `pilot_id`, `aircraft_id`, `zone_code` з передумов, `window_start` = момент надсилання цього запиту (UTC) + 6 год 30 хв (обчислюється безпосередньо перед запитом, без фіксованих дат), `window_end` за передумовою, `requested_altitude_metres` і `flight_purpose` валідні. Запам'ятати `id` заявки.
2. POST `/flight-requests/{id}/validate`. Авторизація: сесія оператора. Без тіла.
3. GET `/flight-requests/{id}`. Авторизація: сесія оператора.

## Expected result
Крок 2: успішна відповідь, не `4xx` і не `422` (код і форма тіла успішного `validate` у «03 — API Contract» не описані, тому конкретний код не стверджується). Крок 3: успішна відповідь (код успіху в «03 — API Contract» не названо; `200` за REST-конвенцією), `state` = `DRAFT`.
