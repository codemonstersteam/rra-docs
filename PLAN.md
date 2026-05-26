# План разработки rra-docs на Go — маленькими шагами

Этот план — последовательность маленьких шагов, в которой проектирование и
реализация идут строго по скиллам из `skills/`:

- `skills/program-design/SKILL.md` — opus, проектный пакет (12 шагов).
- `skills/component-tests/SKILL.md` — Gherkin как исполняемая спецификация.
- `skills/program-implementation/SKILL.md` — sonnet, реализация по тикетам (TBD).

Принцип нарезки из всех трёх скиллов: **один внешний вход = один slice = один
тикет = одна ветка = один PR**. Внешний вход у `rra-docs` — CLI-подкоманда.
Семь подкоманд → семь слайсов → семь маленьких шагов реализации, каждый из
которых даёт работающую команду. Плюс один поздний тикет (S8) — флаг-расширение
семантического тира L6, не новая подкоманда.

---

## Жёсткий гейт скилла program-design (Шаг 0)

`program-design` **не стартует**, пока на входе нет: зафиксированного
контракта, карты режимов отказа в README и написанных Gherkin-сценариев.
У `rra-docs` нет HTTP, поэтому роль контракта (источника истины о форме
вход/выхода) играют два артефакта:

1. **CLI-контракт** — команды, флаги, коды возврата (`api-specification/cli.md`).
2. **Схема отчёта** — JSON Schema машинного выхода (`api-specification/report.schema.json`).

Это адаптация, а не послабление: гейт существует, чтобы до проектирования была
зафиксирована неизменная форма чёрного ящика. Для CLI это командная поверхность +
схема вывода, не OpenAPI. Поэтому фазы 1–3 ниже идут **до** проектирования (фаза 4)
и реализации (фаза 5).

---

## Фаза 0 — каркас репозитория (chore, 1 PR)

Маленький шаг, чтобы main стал зелёным и было куда коммитить.

- `go mod init github.com/codemonstersteam/rra-docs`, Go 1.23+.
- Раскладка: `cmd/rra-docs/` (точка входа), `internal/slice/<name>/` (слайсы),
  `internal/io/` (автономные I/O-объекты), `internal/domain/` (сообщения).
- CLI-роутер (stdlib `flag` + subcommand switch; без тяжёлых фреймворков).
- `rra-docs version` работает, `go test ./...` зелёный (пусть пока пусто).
- CI на PR: `go vet`, `go test`, `gofmt -l`. Линтер прозы на саму репу — позже.

**Готово:** `go build ./... && ./rra-docs version` печатает версию; CI зелёный.

## Фаза 1 — intent (Шаг 1 program-design)

- `docs/intent.md` — задача `rra-docs` одной фразой:
  «Измерить пригодность документации репозитория для работы четырёх
  JTBD-потребителей и выдать четыре независимых score + список пробелов».

Если в одну фразу не лезет — слайс слишком большой (он не лезет, поэтому ниже
семь slice-ов, у каждого свой `intent` строкой).

## Фаза 2 — контракт (Шаг 1 program-design, гейт)

Ветка `feat/contract`.

- `api-specification/cli.md` — семь подкоманд, общие флаги (`--format`,
  `--up-to`, `--config`, `--out`), коды возврата `0/1/2`.
- `api-specification/report.schema.json` — JSON Schema отчёта: четыре
  JTBD-секции (`PASS/FAIL/PARTIAL` + score + пробелы), список нарушений с
  `file:line`, метаданные прогона.
- `README.md` раздел **«Карта режимов отказа»** — по интеграциям:

  | Интеграция | error.code | Код возврата | Действие пользователя |
  |---|---|---|---|
  | RepoStore (ФС) | `path_not_found` | 2 | проверить путь |
  | RepoStore (ФС) | `read_error` | 2 | проверить права/кодировку |
  | LinterRunner | `tool_missing` | 2 | установить Vale/markdownlint |
  | LinterRunner | `tool_failed` | 2 | смотреть stderr инструмента |
  | LLMClient | `llm_rate_limited` | 2 | ретрай с backoff |
  | LLMClient | `llm_unavailable` | 2 | повторить позже |
  | LLMClient | `llm_budget_exceeded` | 2 | поднять бюджет токенов |

**Готово:** контракт и схема закоммичены; README содержит карту режимов отказа,
покрывающую все четыре интеграции (`RepoStore`, `LinterRunner`, `LLMClient`,
`ReportSink`).

## Фаза 3 — компонентные тесты (Шаг 2.0 + Шаг 2 component-tests)

Ветка `test/component-skeleton`, затем по ветке на слой.

- **Раннер** (Шаг 2.0): godog + фикстур-репозитории (`testdata/repo-good`,
  `testdata/repo-bad`) + базовые степы (запуск CLI, проверка кода возврата,
  проверка поля JSON, присутствие/непустота поля). LLM-зависимые сценарии бьют в
  **стаб LLM-эндпоинта** (адрес через env), не в реальный Anthropic.
- **Сценарии** (Шаг 2): на каждую подкоманду — 1 happy-path + по сценарию на
  каждый различимый режим отказа её интеграций (формула
  `N = N_подкоманд + Σ режимы_отказа`). Пишутся **до** реализации слайса и
  ведут его от красного к зелёному.

**Готово:** smoke зелёный (full pipeline), каждый базовый степ вызван из
Gherkin хотя бы раз, `.feature`-файлы покрывают семь подкоманд.

## Фаза 4 — проектный пакет (program-design, Шаги 1–12)

Ветка `feat/design-audit-docs`. Один дизайн-PR на весь продукт.
Артефакт — `docs/design/audit-docs/`:

- `intent.md`, `slices.md` (таблица семи слайсов),
- `messages.md` — каталог доменных структур (поля неэкспортируемые,
  создаются конструкторами): `AuditTarget`, `MarkdownDoc`, `ReadabilityScore`,
  `StyleFindings`, `StructureReport`, `JTBDCard`, `JTBDResult`, `Claim`,
  `DriftFinding`, `Report`, `Violation`, `Error`;
- `slices/01..07-*.md` — дерево модулей, контракты, антецеденты/консеквенты,
  таблица `## Gherkin-mapping`, таблица юнит-тестов по формуле;
- `infrastructure.md` — CLI-роутер + автономные I/O-объекты;
- `contracts-graph.md` — граф вызовов каждого слайса + сверка;
- `backlog.md` — семь тикетов + хендофф-чеклист (мерж дизайн-PR = аппрув).

### I/O-объекты (Шаг 6) — общие для слайсов

| Объект | Скрывает | Контракт |
|---|---|---|
| `RepoStore` | ФС/git | `ReadMarkdownDocs(AuditTarget) -> ([]MarkdownDoc, error)`, `ReadStructure(AuditTarget) -> (StructureReport, error)` |
| `LinterRunner` | subprocess | `Run(MarkdownDoc) -> (StyleFindings, error)` |
| `LLMClient` | Anthropic API | `Simulate(JTBDPrompt) -> (JTBDResult, error)` |
| `ReportSink` | stdout/файл | `Write(Report) -> error` |

Сырых `*os.File`, `exec.Command`, `*http.Client` в `Dependencies:` контрактов и
в `Deps` головных модулей быть не должно — чек-лист `Dependencies:` из Шага 5.

### Семь слайсов (порядок = дешёвое-и-ценное первым)

| # | Slice | Подкоманда | Слой | Новые интеграции | Логика-листья (юнит-тесты по формуле) |
|---|---|---|---|---|---|
| S1 | `structure` | `rra-docs structure` | L3 | RepoStore, ReportSink | `NewAuditTarget`, `checkStructure` |
| S2 | `readability` | `rra-docs readability` | L1 | — | `fleschKincaid`, `obornevaRus`, `scoreReadability` |
| S3 | `jtbd-presence` | `rra-docs jtbd` | L4 | — | `matchHeadings`, `buildJTBDCard` (×4 потребителя) |
| S4 | `style` | `rra-docs style` | L2 | LinterRunner | `aggregateFindings` |
| S5 | `jtbd-fitness` | `rra-docs fitness` | L5 | LLMClient | `buildJTBDPrompt`, `scoreFitness` |
| S6 | `consistency` | `rra-docs consistency` | L6a/L6b | — | `extractClaims`, `verifyAgainstRepo`, `diffSpecs` |
| S7 | `audit` | `rra-docs audit` | L1–L6 | — | `shortCircuit` (дешёвое-первым), `mergeJTBD` |
| S8 | `consistency --semantic` | расширение S6 (поздний тикет) | L6c | LLMClient | `buildClaimPrompt`, `judgePair` |

S1 первым: ставит `RepoStore` + `ReportSink` + схему отчёта на простейшем слое
(наличие файлов). S2–S3 — чистая логика, ноль новых интеграций. S4 добавляет
`LinterRunner`. **S5 — единственный базовый слайс с LLM** (`LLMClient`). S6
детерминированный: извлекает проверяемые утверждения из доки (ссылки, пути,
fenced-команды, зависимости, env, подкоманды) и сверяет их с ФС/кодом —
LLMClient ему не нужен; работает на произвольной репе и degrade-ит дисциплина-
сверку (`intent`/`messages`/`contracts-graph`) в `N/A`, если файлов нет. S7
собирает пайплайн из **уже протестированных** логических модулей (не вызывает
головы других слайсов — переиспользует их листья), реализует short-circuit «не
звать LLM, если L4 упал» и правило «четыре score, не усредняем». S8 (поздний,
опциональный) добавляет семантический LLM-тир L6 за флагом `--semantic`:
строго ограниченный (извлечь утверждение → механически проверить, либо судить
предъявленную пару), никакого «прочитай весь репозиторий».

### Пример дерева модулей слайса S2 `readability` (Шаг 3)

```
parseReadabilityArgs(args)              -> Request            # ингресс-адаптер: только парсинг
runReadability(req) -> Result<Report, Error>:                # головной модуль (труба)
   | NewAuditTarget(req)                -> AuditTarget        # конструктор: валидация пути
   | store.ReadMarkdownDocs(target)     -> []MarkdownDoc      # I/O: RepoStore (чтение)
   | scoreReadability(docs)             -> ReadabilityScore   # чистая логика (FK + Оборнева)
   | buildReport(score)                 -> Report             # чистая логика
   | sink.Write(report)                 -> ()                 # I/O: ReportSink (запись)
```

Юнит-тесты (Шаг 8.1): `NewAuditTarget` (happy + ветки: пустой путь, не существует,
не директория), `fleschKincaid` (happy + пустой текст), `obornevaRus` (happy),
`scoreReadability` (happy). Головной модуль, адаптер, оба I/O — **не** юнитятся,
их зеленит Gherkin.

## Фаза 5 — реализация по тикетам (program-implementation, TBD)

После мержа дизайн-PR (= аппрув) — семь маленьких шагов S1→S7. Каждый тикет:

1. Ветка `feat/slice-<name>` от свежего main.
2. Восходящий порядок: сообщения → конструкторы (+ юнит-тесты по формуле) →
   логика (+ юниты) → I/O-объекты (без юнитов) → головной модуль (без юнитов) →
   ингресс-адаптер → подключение подкоманды в CLI-роутере.
3. Никаких моков: юнит-тесты только над чистыми функциями и конструкторами.
   I/O и голова — через Gherrkin по таблице `## Gherkin-mapping`.
4. `go test ./...` + компонентные тесты зелёные → `backlog.md` и `devlog.md`
   обновлены → pre-push grep-самопроверка дисциплины → PR.

**Готово по продукту:** все семь тикетов в main, `rra-docs audit .` проходит сам
на себе, `testdata/repo-good` даёт четыре PASS, `testdata/repo-bad` — конкретные
пробелы с `file:line` ещё до запуска LLM.

---

## Карта шагов на скиллы (одним взглядом)

| Фаза | Что делаем | Скилл / шаг |
|---|---|---|
| 0 | каркас, CLI-роутер, CI | — (chore) |
| 1 | `intent.md` | program-design Шаг 1 |
| 2 | CLI-контракт + JSON Schema + карта отказов | program-design Шаг 0 (гейт), component-tests Шаг 0 |
| 3 | godog-раннер + Gherkin на 7 подкоманд | component-tests Шаги 0–5 |
| 4 | проектный пакет `docs/design/audit-docs/` | program-design Шаги 1–12 |
| 5 | реализация S1→S7 по тикетам | program-implementation Шаги 0–9 |

## Принципы (общие для всех шагов)

- Дешёвое-первым: L1/L3/L4 и ядро L6 (ноль интеграций) → L2 (subprocess) →
  L5 и семантический тир L6c (LLM). LLM зовётся только там, где дёшево нельзя.
- Каждый слайс самостоятельно ценен и запускается отдельной подкомандой.
- `rra-docs` подчиняется правилу «остановиться и сообщить»: при противоречии в
  спецификации — стоп, не «реализуем как-нибудь».
- RRA правдив сам себе: I/O изолирован в объектах, логика — чистые функции;
  `rra-docs audit .` обязан проходить собственный аудит.
