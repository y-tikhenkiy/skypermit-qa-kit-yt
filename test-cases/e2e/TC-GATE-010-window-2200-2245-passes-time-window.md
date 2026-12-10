# TC-GATE-010: Вікно 22:00–22:45 поза поправленою комендантською годиною KBP-CTR-3 проходить TIME_WINDOW

**ID:** TC-GATE-010
**Type:** E2E
**Doc ref:** «06 — Business Rules» §1.4 таблиця curfew — `KBP-CTR-3`: «23:00–05:00» (`A-7` §1), «narrows the `ZC-2026.1` general value of 22:00–06:00; `A-7` §4 states the amendment governs where the two disagree»; Jira SKY-6, AC5. Часовий пояс зони документація не фіксує, `Europe/Kyiv` — припущення за кодом (`lib/curfew.ts`).

## Preconditions
- Оператор залогінений, його `authorisation_level` не нижче `L2` (вимога зони `KBP-CTR-3`).
- Пілот з рейтингом `R_ADVANCED` або `R_BVLOS`, сертифікація чинна на `window_start`; літак із weight band `C0`–`C2`; висота польоту не більша за 120 м. Жодна інша заявка цього літака в стані `APPROVED` чи `UNDER_REVIEW` не перетинається з вікном.
- Час вікна задано за `Europe/Kyiv`, часовий пояс браузера теж `Europe/Kyiv`.
- Існує заявка в стані `DRAFT` для зони `KBP-CTR-3` з вікном польоту 22:00–22:45. Дата вікна не раніше ніж через 7 годин і не пізніше ніж через 60 днів від моменту перевірки, не поблизу переходу на літній чи зимовий час.

## Steps
1. Відкрити сторінку деталей цієї заявки.
2. Натиснути `flight-request-validate-button` («Check before submitting»).

## Expected result
Рядок гейта `TIME_WINDOW` (`flight-request-gate-result-TIME_WINDOW`) показано зі статусом pass (`data-gate-status="PASS"`).
