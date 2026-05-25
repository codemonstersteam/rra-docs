# rra-docs

> Обособленный аудитор документации репозитория: измеряет пригодность
> документации для работы четырёх JTBD-потребителей и выдаёт четыре независимых
> score плюс список пробелов.

Часть продукта **Rational Repository Auditor (RRA)** — критерий №2 («документация
понятна и проста») как самостоятельный продукт. Зонтичная концепция — в
репозитории `rationaldev`.

---

## Что умеет / НЕ умеет

**Умеет:**
- Шестислойная оценка L1–L6 (читаемость, стиль, структура, JTBD-присутствие,
  JTBD-пригодность через LLM, согласованность доки и кода).
- Четыре независимых score по потребителям + конкретные пробелы с `file:line`.
- Markdown для человека и JSON для CI; коды возврата для pre-commit/CI.

**НЕ умеет:**
- Не линтер орфографии и не счётчик покрытия.
- Не усредняет JTBD в одну цифру.
- Не аудитит I/O-границу кода (это критерий №1 — `rra-audit-repo`).

## Стек

| Компонент | Технология |
|-----------|-----------|
| CLI | Go (stdlib) |
| Читаемость L1 | нативные формулы (Flesch-Kincaid, Оборнева) |
| Стиль L2 | Vale, markdownlint-cli2 (subprocess) |
| JTBD-пригодность L5–L6 | Anthropic API |

## CLI

```
rra-docs structure   <path>   # L3 — обязательные файлы и связи
rra-docs readability <path>   # L1 — формулы читаемости
rra-docs jtbd        <path>   # L4 — присутствие секций под каждого потребителя
rra-docs style       <path>   # L2 — Vale + markdownlint
rra-docs fitness     <path>   # L5 — LLM-симуляция 4 ролей
rra-docs consistency <path>   # L6 — согласованность доки и кода
rra-docs audit       <path>   # весь пайплайн, дешёвое-первым, с short-circuit
```

Флаги: `--format md|json`, `--up-to L1..L6`, `--config <file>`, `--out <file|->`.

## Карта режимов отказа

> Заполняется на фазе 2 (контракт). Предварительный набор:

| Интеграция | error.code | Код возврата | Действие пользователя |
|---|---|---|---|
| RepoStore (ФС) | `path_not_found` | 2 | проверить путь |
| RepoStore (ФС) | `read_error` | 2 | проверить права/кодировку |
| LinterRunner | `tool_missing` | 2 | установить Vale/markdownlint |
| LinterRunner | `tool_failed` | 2 | смотреть stderr инструмента |
| LLMClient | `llm_rate_limited` | 2 | ретрай с backoff |
| LLMClient | `llm_unavailable` | 2 | повторить позже |
| LLMClient | `llm_budget_exceeded` | 2 | поднять бюджет токенов |

## Запуск

```bash
go run ./cmd/rra-docs audit .
```

## Документация

```
README.md (что это, как запустить)
  → CONCEPT.md (зачем и как устроена оценка L1–L6)
    → PLAN.md (план разработки маленькими шагами)
      → docs/concept-docs-readability.md (научная база L1–L3)
        → skills/ (дисциплина проектирования и реализации)
```

## Статус

Концепция и план готовы. Код — на фазе 0 (каркас). См. `backlog.md`.
