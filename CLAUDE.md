# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Мета проєкту

QA-кит для застосунку **skypermit** (Next.js + Supabase, код лежить у `../skypermit`). Цей репозиторій використовується переважно для **генерації тест-кейсів і тест-планів** на основі документації skypermit, а **не** для написання автоматизованих тестів.

Документація живе в Confluence, простір **SkyPermit Docs** (ключ `SD1`, spaceId `983046`, cloudId `5ac50f2c-971d-416c-a365-ff8d1240b384`). Читай її через Atlassian MCP (`getConfluencePage` за pageId, `searchConfluenceUsingCql` зі `space = SD1`), а не з `../skypermit/docs`:

- «01 — Data Model» (pageId `917522`) — модель даних
- «02 — State Machine» (`885067`) — стани та переходи
- «03 — API Contract» (`983277`) — API-контракт
- «04 — Frontend Spec» (`983298`) — специфікація фронтенду
- «05 — Open Questions» (`983318`) — відкриті питання
- «06 — Business Rules» (`917542`) — бізнес-правила
- «07 — Clarifications» (`917562`) — уточнення
- «08 — UML Diagrams» (`885088`) — UML-діаграми

Тест-кейси мають спиратися на ці документи; у кейсах посилайся на джерело (сторінку Confluence і розділ). Якщо документи суперечать один одному або покривають не все (див. «05 — Open Questions», «07 — Clarifications»), познач це явно, а не вигадуй поведінку.

### Виняток: локальні документи

`.claude/skills/cover-gaps/scripts/uncovered-rules.mjs` не вміє ходити в MCP і досі читає `../skypermit/docs/06-business-rules.md` та `07-clarifications.md` локально. Це свідомий виняток. Якщо Confluence і локальна копія розійдуться, скрипт працюватиме зі застарілими правилами, тож звіряй його вивід із Confluence.

### `data-testid`

Селектори шукай у коді `../skypermit` (`app/`, `components/`), а не в Confluence.

## Структура директорій (плановано)

- `test-cases/` — згенеровані тест-кейси та тест-плани (Markdown).
- `.claude/skills/` — скіли для повторюваних сценаріїв генерації (наприклад, тест-кейси за state machine, за API-контрактом, тест-план).

Наразі в репозиторії є лише `README.md`; ці директорії ще не створені. Створюй їх за потреби відповідно до цієї схеми.

## Заборони щодо `../skypermit`

`../skypermit` — **строго read-only**:

- Не редагуй, не створюй, не видаляй і не перейменовуй файли в `../skypermit`.
- Не запускай там команд, що змінюють стан: `npm install`, збірку, міграції Supabase, `git` з записом (commit, checkout, reset тощо), форматери/лінтери з `--fix`.
- Лише читання: код (`app/`, `components/`, `lib/`, `supabase/`, `tests/`) читай для уточнення деталей і пошуку `data-testid`, не змінюючи. Документацію бери з Confluence, `../skypermit/docs` не читай (окрім винятку вище).
- Усі результати роботи зберігай виключно в цьому репозиторії.

## Команди

Збірки, лінтингу чи тестів у цьому репозиторії немає.
