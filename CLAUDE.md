# CLAUDE.md — Контекст проекта для агента

## Проект

**rra-docs** — обособленный аудитор документации репозитория. Измеряет
пригодность документации для работы четырёх JTBD-потребителей; четыре
независимых score + пробелы. Стек: Go (CLI), внешние линтеры Vale/markdownlint
(L2), Anthropic API (L5–L6). Концепция — `CONCEPT.md`, план — `PLAN.md`.

## Статус модулей

| Модуль | Статус |
|--------|--------|
| Концепция (`CONCEPT.md`) | done |
| План (`PLAN.md`, `backlog.md`) | done |
| intent (`docs/intent.md`) | done |
| Каркас (E0) | todo |
| Контракт + Gherkin (E1, гейт) | todo |
| Проектный пакет (E2) | todo |
| Реализация слайсов S1–S7 (E3–E9) | todo |

## Следующий шаг

E0 — каркас репозитория: `go mod init`, CLI-роутер, CI на PR. Ветка `chore/scaffold`.
Подробности — `PLAN.md` фаза 0 и `backlog.md`.

## Принятые решения

- Один внешний вход = одна CLI-подкоманда = один slice (7 слайсов).
- Роль контракта для CLI играют `api-specification/cli.md` + `report.schema.json`.
- Формулы читаемости (L1) реализуются нативно на Go, без Python-зависимости.
- I/O изолирован в объектах `RepoStore` / `LinterRunner` / `LLMClient` / `ReportSink`.
- Go-модуль: `github.com/codemonstersteam/rra-docs` (орг — codemonstersteam).

## Открытые вопросы

- CLI-фреймворк: stdlib `flag` vs cobra (склоняемся к stdlib).

## Фрейм работы с агентом

> Агент: прочитай `AGENTS.md` и `skills/` перед тем как отвечать.
