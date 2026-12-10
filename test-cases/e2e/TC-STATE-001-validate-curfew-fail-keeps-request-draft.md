# TC-STATE-001: Перевірка заявки з відмовою через комендантську годину KBP-CTR-3 не змінює стан DRAFT

**ID:** TC-STATE-001
**Type:** E2E
**Doc ref:** «04 — Frontend Spec» «Operator portal» — «"Check before submitting" button — calls `POST /flight-requests/{id}/validate` and shows a per-gate pass/fail result without changing state»; «03 — API Contract» endpoint 13 — «Dry-run all gates without changing state»; Jira SKY-6, AC4. Часовий пояс зони документація не фіксує, `Europe/Kyiv` — припущення за кодом (`lib/curfew.ts`).

## Preconditions
- Оператор залогінений, його `authorisation_level` не нижче `L2` (вимога зони `KBP-CTR-3`).
- Пілот з рейтингом `R_ADVANCED` або `R_BVLOS`, сертифікація чинна на `window_start`; літак із weight band `C0`–`C2`; висота польоту не більша за 120 м. Жодна інша заявка цього літака в стані `APPROVED` чи `UNDER_REVIEW` не перетинається з вікном.
- Час вікна задано за `Europe/Kyiv`, часовий пояс браузера теж `Europe/Kyiv`.
- Існує заявка в стані `DRAFT` для зони `KBP-CTR-3` з вікном польоту 23:15–23:45. Дата вікна не раніше ніж через 7 годин і не пізніше ніж через 60 днів від моменту перевірки, не поблизу переходу на літній чи зимовий час.

## Steps
1. Відкрити сторінку деталей цієї заявки.
2. Натиснути `flight-request-validate-button` («Check before submitting»).

## Expected result
Стан заявки (`flight-request-detail-state`) після перевірки залишається `DRAFT`.
