# План разработки rra-docs на Go — маленькими шагами

`rra-docs` — гейт соответствия дисциплине: детерминированное ядро + опциональный
LLM-тир. Проектирование и реализация идут строго по скиллам из `skills/`:
`program-design` (opus, проектный пакет) → `component-tests` (Gherkin) →
`program-implementation` (sonnet, TBD по тикетам).

Принцип нарезки: **один внешний вход = один slice = один тикет = одна ветка =
один PR**. Внешний вход — CLI-подкоманда. Четыре подкоманды ядра (три группы
проверок + агрегирующий гейт) → четыре слайса, плюс поздний тикет S5 —
семантический LLM-тир за флагом `--semantic`.

Дешёвое-первым: ядро (A/B/C) гоняется на каждый коммит без LLM; тир D
(`--semantic`) — на медленном CI или по требованию.

---

## Жёсткий гейт program-design (Шаг 0)

Проектирование не стартует без зафиксированного контракта, карты режимов отказа в
README и Gherkin-сценариев. У CLI роль контракта играют:

1. `api-specification/cli.md` — команды, флаги, коды возврата.
2. `api-specification/report.schema.json` — схема машинного отчёта.

Фазы 1–3 идут **до** проектирования (фаза 4) и реализации (фаза 5).

## Фаза 0 — каркас (chore, 1 PR)

- `go mod init github.com/codemonstersteam/rra-docs`, Go 1.23+.
- Раскладка: `cmd/rra-docs/`, `internal/slice/<name>/`, `internal/io/`,
  `internal/domain/`.
- CLI-роутер (stdlib `flag` + subcommand switch).
- `rra-docs version`, `go test ./...` зелёный. CI на PR: `vet`, `test`, `gofmt`.

**Готово:** `version` печатается, CI зелёный.

## Фаза 1 — intent (Шаг 1)

`docs/intent.md` уже есть: «проверить соответствие репозитория документационной
дисциплине из скиллов — PASS/FAIL для гейта».

## Фаза 2 — контракт (гейт)

Ветка `feat/contract`.

- `api-specification/cli.md` — четыре подкоманды + флаг `--semantic`, флаги
  (`--slice`, `--format`, `--out`, `--llm-provider`, `--llm-base-url`,
  `--llm-model`), коды возврата `0/1/2`.
- `api-specification/report.schema.json` — нарушения по группам (A наличие / B
  форма / C согласованность / D семантика) с `file:line` и причиной.
- README раздел **«Карта режимов отказа»**:

  | Интеграция | error.code | Код | Действие пользователя |
  |---|---|---|---|
  | RepoStore (ФС) | `path_not_found` / `read_error` | 2 | проверить путь/права |
  | LLMClient (тир D) | `llm_rate_limited` / `llm_unavailable` / `llm_budget_exceeded` | 2 | ретрай / позже / поднять бюджет |

**Готово:** контракт зафиксирован, карта отказов покрывает ФС и LLM.

## Фаза 3 — компонентные тесты (component-tests)

godog + фикстуры: `testdata/pkg-good` (полный согласованный пакет),
`testdata/pkg-bad` (нет строки аппрува, рассинхрон Gherkin-mapping, сырой
`*sql.DB` в `Input (data)`, расплывчатый intent). Базовые степы (запуск CLI, код
возврата, поле JSON, `file:line`). Сценарии `--semantic` бьют в **стаб
LLM-эндпоинта**. На каждую подкоманду — happy + сценарий на отказ ФС; для
`--semantic` — happy + отказ LLM.

**Готово:** smoke зелёный, `.feature` покрывают подкоманды.

## Фаза 4 — проектный пакет (program-design, Шаги 1–12)

`docs/design/gate/`: `slices.md`, `messages.md` (`AuditTarget`, `DesignPackage`,
`HandoffChecklist`, `SliceCard`, `ContractsGraph`, `GherkinScenario`,
`SemanticVerdict`, `Violation`, `Report`, `Error`), карточки слайсов (дерево
модулей + контракты + `## Gherkin-mapping` + таблица юнит-тестов),
`infrastructure.md`, `contracts-graph.md`, `backlog.md` с хендофф-чеклистом.

### I/O-объекты (Шаг 6)

| Объект | Скрывает | Контракт |
|---|---|---|
| `RepoStore` | ФС/git | `ReadDesignPackage(AuditTarget) -> (DesignPackage, error)`, `ReadFeatures(AuditTarget) -> ([]GherkinScenario, error)` |
| `LLMClient` | LLM: Anthropic native / OpenAI-совм. (ADR 0001) | `Judge(SemanticPrompt) -> (SemanticVerdict, error)` |
| `ReportSink` | stdout/файл | `Write(Report) -> error` |

### Слайсы

| # | Slice | Подкоманда | Группа | Новые I/O | Логика-листья (юнит-тесты по формуле) |
|---|---|---|---|---|---|
| S1 | `artifacts` | `rra-docs artifacts` | A. наличие | RepoStore, ReportSink | `NewAuditTarget`, `checkRequiredFiles` |
| S2 | `handoff` | `rra-docs handoff` | B. форма | — | `parseHandoff`, `checkApprovalLine`, `checkGraphMarks` |
| S3 | `consistency` | `rra-docs consistency` | C. согласованность | — | `linkMessages`, `linkGraphSignatures`, `mapGherkinThens` |
| S4 | `check` | `rra-docs check` | A+B+C | — | `mergeViolations`, `decideGate` |
| S5 | `check --semantic` | флаг S4 (поздний) | D. семантика (LLM) | LLMClient | `buildSemanticPrompt`, `parseVerdict` |

S1 первым: ставит `RepoStore` + `ReportSink` + схему отчёта на простейшей проверке
(наличие файлов). S2 — разбор хендофф-чеклиста (строгий regex строки аппрува).
S3 — перекрёстные ссылки пакета. S4 собирает пайплайн из уже протестированных
листьев, агрегирует нарушения, решает `PASS/FAIL`. **S5 (поздний, опциональный)**
добавляет LLM-тир за флагом `--semantic`: строго ограниченный (судит
предъявленный артефакт → `Y/N` + цитата), никакого «прочитай весь репозиторий».

### Пример дерева модулей слайса S2 `handoff` (Шаг 3)

```
parseHandoffArgs(args)                 -> Request               # адаптер: только парсинг
runHandoff(req) -> Result<Report, Error>:                       # голова (труба)
   | NewAuditTarget(req)               -> AuditTarget           # конструктор: валидация пути
   | store.ReadDesignPackage(target)   -> DesignPackage         # I/O: RepoStore
   | parseHandoff(pkg)                 -> HandoffChecklist      # чистая логика: разбор markdown
   | checkApprovalLine(checklist)      -> []Violation           # чистая логика: строгий regex
   | checkGraphMarks(pkg)              -> []Violation           # чистая логика
   | buildReport(violations)           -> Report                # чистая логика
   | sink.Write(report)                -> ()                    # I/O: ReportSink
```

Юнит-тесты: `NewAuditTarget` (happy + ветки), `parseHandoff` (happy + нет секции),
`checkApprovalLine` (happy + `[ ]` + неверный формат даты/handle),
`checkGraphMarks` (happy + незакрытый слайс). Голова, адаптер, I/O — не юнитятся.

## Фаза 5 — реализация по тикетам (program-implementation, TBD)

S1→S4 (S5 позже), восходящий порядок, никаких моков, каждый тикет — отдельная
ветка/PR, `go test` + компонентные тесты зелёные, pre-push grep-самопроверка.

**Готово по продукту:** `rra-docs check testdata/pkg-good` → PASS;
`rra-docs check testdata/pkg-bad` → FAIL с конкретными пунктами и `file:line`;
`rra-docs check .` проходит сам на себе.

---

## Карта шагов на скиллы

| Фаза | Что делаем | Скилл / шаг |
|---|---|---|
| 0 | каркас, CLI-роутер, CI | — (chore) |
| 1 | `intent.md` | program-design Шаг 1 |
| 2 | CLI-контракт + JSON Schema + карта отказов | program-design Шаг 0 (гейт), component-tests Шаг 0 |
| 3 | godog-раннер + Gherkin на подкоманды | component-tests Шаги 0–5 |
| 4 | проектный пакет `docs/design/gate/` | program-design Шаги 1–12 |
| 5 | реализация S1→S4 (+ поздний S5) по тикетам | program-implementation Шаги 0–9 |

## Принципы

- Одна задача — хорошо: только соответствие дисциплине, без оценки качества.
- Дешёвое-первым: детерминированное ядро (A/B/C) на каждый коммит → LLM-тир D
  (`--semantic`) на семантику, по требованию. LLM зовётся, где механически нельзя.
- Источник требований — сами скиллы; при изменении скилла обновляется и гейт.
- RRA правдив сам себе: `rra-docs check .` обязан проходить.
