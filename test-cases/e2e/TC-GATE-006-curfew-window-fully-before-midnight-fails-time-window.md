# TC-GATE-006: Вікно 23:15–23:45 повністю в комендантській годині KBP-CTR-3 провалює TIME_WINDOW

**ID:** TC-GATE-006
**Type:** E2E
**Doc ref:** «06 — Business Rules» §1.4 TIME_WINDOW — «No part of the window may fall inside the zone's curfew, if it has one. Evaluated minute-by-minute across the whole window, not just the endpoints.»; §1.4 таблиця curfew — `KBP-CTR-3`: «23:00–05:00» (`A-7` §1); §6 — `TIME_WINDOW` «Falls within curfew — KBP-CTR-3/ODS-CTR-5» → `A-7 §1`; «03 — API Contract» «The 422 body» — «Every 422 names the gate that failed and cites the rule that governed the decision»; Jira SKY-6, AC1. Часовий пояс зони документація не фіксує, `Europe/Kyiv` — припущення за кодом (`lib/curfew.ts`).

## Preconditions
- Оператор залогінений, його `authorisation_level` не нижче `L2` (вимога зони `KBP-CTR-3`).
- Пілот з рейтингом `R_ADVANCED` або `R_BVLOS`, сертифікація чинна на `window_start`; літак із weight band `C0`–`C2`; висота польоту не більша за 120 м. Жодна інша заявка цього літака в стані `APPROVED` чи `UNDER_REVIEW` не перетинається з вікном.
- Час вікна задано за `Europe/Kyiv`, часовий пояс браузера теж `Europe/Kyiv`.
- Існує заявка в стані `DRAFT` для зони `KBP-CTR-3` з вікном польоту 23:15–23:45. Дата вікна не раніше ніж через 7 годин і не пізніше ніж через 60 днів від моменту перевірки, не поблизу переходу на літній чи зимовий час.

## Steps
1. Відкрити сторінку деталей цієї заявки з відкритою вкладкою Network у DevTools.
2. Натиснути `flight-request-validate-button` («Check before submitting»).

## Expected result
Рядок гейта `TIME_WINDOW` (`flight-request-gate-result-TIME_WINDOW`) показано зі статусом fail (`data-gate-status="FAIL"`). У вкладці Network відповідь на `POST /api/v1/flight-requests/{id}/validate` має статус `422` і тіло з `failing_gate` = `TIME_WINDOW` та `rule_reference` = `A-7 §1`.
