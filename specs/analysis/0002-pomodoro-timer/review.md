---
description: Ревью кода для 0002-pomodoro-timer.
standard: specs/.instructions/analysis/review/standard-review.md
standard-version: v1.2
parent: specs/analysis/0002-pomodoro-timer/plan-dev.md
index: specs/analysis/README.md
milestone: v0.1.0
status: OPEN
---

# review: 0002 Pomodoro timer

**Ветка:** 0002-pomodoro-timer
**Base:** main

## Контекст ревью

> Секция заполняется при /review-create (до начала разработки).
> Содержит все ссылки, необходимые code-reviewer при запуске /review.

### Постановка

| Документ | Путь |
|----------|------|
| Discussion | `specs/analysis/0002-pomodoro-timer/discussion.md` |
| Design | `specs/analysis/0002-pomodoro-timer/design.md` |
| Plan Tests | `specs/analysis/0002-pomodoro-timer/plan-test.md` |
| Plan Dev | `specs/analysis/0002-pomodoro-timer/plan-dev.md` |

### pomodoro-timer (critical-medium)

| Секция | Путь | Что проверяем |
|--------|------|----------------|
| § 1 Назначение | `specs/docs/pomodoro-timer.md#назначение-и-критичность` | ADDED: новый сервис SPA |
| § 2 API контракты | `specs/docs/pomodoro-timer.md#api-контракты` | ADDED: SPA без HTTP API, browser APIs |
| § 3 Data Model | `specs/docs/pomodoro-timer.md#data-model` | ADDED: Zustand store 10 полей + localStorage |
| § 4 Потоки данных | `specs/docs/pomodoro-timer.md#потоки-данных` | ADDED: 8 runtime-сценариев |
| § 5 Code Map | `specs/docs/pomodoro-timer.md#code-map` | ADDED: структура модулей src/pomodoro-timer/ |
| § 7 Доменная модель | `specs/docs/pomodoro-timer.md#доменная-модель` | ADDED: Timer, TimerSettings, 4 события |
| § 8 Автономия | `specs/docs/pomodoro-timer.md#границы-автономии-llm` | 12 областей: Свободно/Флаг/CONFLICT |
| § 9 Planned Changes | `specs/docs/pomodoro-timer.md#planned-changes` | **Эталон для P1-сверки** |

### Системная документация

- `specs/docs/.system/overview.md`
- `specs/docs/.system/conventions.md`
- `specs/docs/.system/testing.md`
- `specs/docs/.system/infrastructure.md` *(INFRA TASK-1..3 затрагивают scaffold)*

### Tech-стандарты

| Технология | Стандарт |
|------------|----------|
| react | `specs/docs/.technologies/standard-react.md` |
| typescript | `specs/docs/.technologies/standard-typescript.md` |
| tailwind-css | `specs/docs/.technologies/standard-tailwind-css.md` |

### Процесс разработки

- [validation-development.md](/.github/.instructions/development/validation-development.md)
