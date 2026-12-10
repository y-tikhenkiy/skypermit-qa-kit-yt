# TC-GATE-012: Відмова через комендантську годину KBP-CTR-3 цитує правило A-7 §1

**ID:** TC-GATE-012
**Type:** E2E
**Doc ref:** «06 — Business Rules» §6 — `TIME_WINDOW` «Falls within curfew — `KBP-CTR-3`/`ODS-CTR-5`» → `A-7 §1`; «Falls within curfew — other zones» → `ZC-2026.1 §3`; «03 — API Contract» «The 422 body» — «`rule_reference`: Document + section responsible for the rule»; Jira SKY-6, AC2. Часовий пояс зони документація не фіксує, `Europe/Kyiv` — припущення за кодом (`lib/curfew.ts`).

## Preconditions
- Оператор залогінений, його `authorisation_level` не нижче `L2` (вимога зони `KBP-CTR-3`).
- Пілот з рейтингом `R_ADVANCED` або `R_BVLOS`, сертифікація чинна на `window_start`; літак із weight band `C0`–`C2`; висота польоту не більша за 120 м. Жодна інша заявка цього літака в стані `APPROVED` чи `UNDER_REVIEW` не перетинається з вікном.
- Час вікна задано за `Europe/Kyiv`, часовий пояс браузера теж `Europe/Kyiv`.
- Існує заявка в стані `DRAFT` для зони `KBP-CTR-3` з вікном польоту 23:15–23:45. Дата вікна не раніше ніж через 7 годин і не пізніше ніж через 60 днів від моменту перевірки, не поблизу переходу на літній чи зимовий час.

## Steps
1. Відкрити сторінку деталей цієї заявки з відкритою вкладкою Network у DevTools.
2. Натиснути `flight-request-validate-button` («Check before submitting»).

## Expected result
У рядку гейта `TIME_WINDOW` (`flight-request-gate-result-TIME_WINDOW`) під повідомленням про відмову показано посилання на правило `A-7 §1`. У вкладці Network відповідь на `POST /api/v1/flight-requests/{id}/validate` має статус `422` і тіло з `failing_gate` = `TIME_WINDOW` та `rule_reference` = `A-7 §1`.
