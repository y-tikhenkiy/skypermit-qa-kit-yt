# TC-GATE-013: Під час відмови TIME_WINDOW через комендантську годину KBP-CTR-3 гейти PILOT, AIRCRAFT і ZONE показані як pass

**ID:** TC-GATE-013
**Type:** E2E
**Doc ref:** «06 — Business Rules» «Evaluation order» — «Gates run in a fixed order and evaluation stops at the first failure: `PILOT` → `AIRCRAFT` → `ZONE` → `TIME_WINDOW`»; «04 — Frontend Spec» — «"Check before submitting" button ... shows a per-gate pass/fail result without changing state»; Jira SKY-6, AC3. Показ pass для гейтів перед тим, що не пройшов, виводить клієнт із порядку гейтів: документація 04 цього прямо не описує. Часовий пояс зони документація не фіксує, `Europe/Kyiv` — припущення за кодом (`lib/curfew.ts`).

## Preconditions
- Оператор залогінений, його `authorisation_level` не нижче `L2` (вимога зони `KBP-CTR-3`).
- Пілот з рейтингом `R_ADVANCED` або `R_BVLOS`, сертифікація чинна на `window_start`; літак із weight band `C0`–`C2`; висота польоту не більша за 120 м. Жодна інша заявка цього літака в стані `APPROVED` чи `UNDER_REVIEW` не перетинається з вікном.
- Час вікна задано за `Europe/Kyiv`, часовий пояс браузера теж `Europe/Kyiv`.
- Існує заявка в стані `DRAFT` для зони `KBP-CTR-3` з вікном польоту 23:15–23:45. Дата вікна не раніше ніж через 7 годин і не пізніше ніж через 60 днів від моменту перевірки, не поблизу переходу на літній чи зимовий час.

## Steps
1. Відкрити сторінку деталей цієї заявки.
2. Натиснути `flight-request-validate-button` («Check before submitting»).

## Expected result
Рядки гейтів `PILOT`, `AIRCRAFT` і `ZONE` (`flight-request-gate-result-PILOT`, `flight-request-gate-result-AIRCRAFT`, `flight-request-gate-result-ZONE`) показано зі статусом pass (`data-gate-status="PASS"`).
