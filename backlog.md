# Backlog — rra-docs

Верхнеуровневый список работ. Порядок — из [`PLAN.md`](./PLAN.md): сначала гейт
(контракт + Gherkin), потом проектный пакет, потом семь слайсов по правилу
«один тикет = один slice = одна ветка = один PR».

---

## E0. Каркас (chore)

Go-модуль, раскладка (`cmd/`, `internal/slice`, `internal/io`, `internal/domain`),
CLI-роутер, `rra-docs version`, CI на PR (`vet` + `test` + `gofmt`).
**Готово:** main зелёный, `version` печатается.

## E1. Контракт + Gherkin (гейт program-design)

- `docs/intent.md` — задача одной фразой.
- `api-specification/cli.md` — 7 подкоманд, флаги, коды возврата.
- `api-specification/report.schema.json` — схема машинного отчёта.
- README раздел «Карта режимов отказа» (RepoStore / LinterRunner / LLMClient).
- godog-раннер + фикстуры `testdata/repo-good|repo-bad` + базовые степы.
- Gherkin на каждую подкоманду: happy + режимы отказа.
**Готово:** smoke зелёный; контракт зафиксирован.

## E2. Проектный пакет (program-design, Шаги 1–12)

`docs/design/audit-docs/`: `slices.md`, `messages.md`, 7 карточек слайсов,
`infrastructure.md`, `contracts-graph.md`, `backlog.md` с хендофф-чеклистом.
**Готово:** дизайн-PR смержен (= аппрув оператора).

## E3–E9. Слайсы (program-implementation)

| Тикет | Slice | Подкоманда | Слой | Новые I/O |
|---|---|---|---|---|
| S1 | `structure` | `structure` | L3 | RepoStore, ReportSink |
| S2 | `readability` | `readability` | L1 | — |
| S3 | `jtbd-presence` | `jtbd` | L4 | — |
| S4 | `style` | `style` | L2 | LinterRunner |
| S5 | `jtbd-fitness` | `fitness` | L5 | LLMClient |
| S6 | `consistency` | `consistency` | L6a/L6b | — |
| S7 | `audit` | `audit` | L1–L6 | — |
| S8 | `consistency --semantic` | (флаг S6, поздний) | L6c | LLMClient |

Каждый тикет — отдельная ветка/PR, восходящая реализация, юнит-тесты по формуле
на конструкторы и логику, Gherkin зелёный для своей подкоманды.

S6 — детерминированный: извлекает проверяемые утверждения из доки и сверяет с
ФС/кодом (работает на любой репе; дисциплина-сверка degrade-ит в `N/A`, если
`intent`/`messages`/`contracts-graph` отсутствуют). LLM появляется только в
базовом S5 и опциональном позднем S8.

## E10. Эталонные фикстуры

`repo-good` (проходит 4 JTBD) и `repo-bad` (конкретные пробелы с `file:line`) +
снэпшот-тесты `rra-docs` против обоих. **Готово:** регрессии детектора ловятся
снэпшотами.

---

## Принципы работы с backlog

- Тикет не стартует без `intent` слайса и согласованного `contracts-graph.md`.
- TBD: main всегда зелёный, ветки живут часы–день.
- При противоречии в спецификации — **остановиться и сообщить**.
- `rra-docs audit .` обязан проходить сам на себе.
