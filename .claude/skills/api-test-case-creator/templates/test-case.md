# <ID>: <назва перевірки>

**ID:** <ID>
**Type:** API
**Doc ref:** <назва сторінки Confluence> <розділ> — «<цитата правила>»

## Preconditions
- <умова>

## Steps
1. <МЕТОД> `<шлях відносно /api/v1>`. Авторизація: <сесія оператора | `X-Reviewer-Id` | немає>. Тіло: <поля, суттєві для перевірки, або «без тіла»>.

## Expected result
<статус-код і, для 422, тіло з failing_gate, rule_reference і message>
