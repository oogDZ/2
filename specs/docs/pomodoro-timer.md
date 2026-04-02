---
description: pomodoro-timer — standalone SPA для управления временем по технике Pomodoro, обратный отсчёт, уведомления, настройки в localStorage.
standard: specs/.instructions/docs/service/standard-service.md
criticality: critical-low
---

# pomodoro-timer

## Назначение

Сервис `pomodoro-timer` — единственный модуль системы. Зона ответственности: управление жизненным циклом помодоро-таймера — обратный отсчёт, чередование интервалов (работа → короткий отдых → длинный перерыв после 4 помодоро), хранение состояния и пользовательских настроек в localStorage, генерация звуковых и браузерных уведомлений при завершении интервала, корректная работа при скрытой вкладке. Сервис является SPA и взаимодействует только с пользователем через браузер — без серверных запросов, без других сервисов. Потребители: пользователь напрямую через браузер.

Сервис не имеет серверной части — все вычисления выполняются в браузере. Внешних API не вызывает, с другими сервисами не взаимодействует.

**Обоснование критичности:** Уровень `critical-low` — сервис является standalone инструментом для личного управления временем. При недоступности пользователи испытывают неудобство, однако существуют обходные пути: внешние помодоро-приложения, браузерные расширения. Основной бизнес-процесс (управление задачами) не зависит от работы таймера.

## API контракты

*Сервис не предоставляет публичных API — является standalone SPA без HTTP-endpoints. Взаимодействие только через browser-native APIs: Notification API (REQ-15), Page Visibility API (REQ-11), localStorage (REQ-5, REQ-7, REQ-12, REQ-14).*

## Data Model

Сервис использует localStorage для хранения состояния таймера и пользовательских настроек. Единое персистентное хранилище через Zustand persist middleware с ключом `pomodoro-timer-store`.

### pomodoro-timer-store (localStorage)

Схема персистентного состояния (сериализуется через `zustand/middleware/persist`):

| Поле | Тип | Constraints | Описание |
|------|-----|------------|----------|
| `workDuration` | `number` | DEFAULT 25, CHECK [1, 90] | Длительность рабочего интервала (мин) |
| `shortBreakDuration` | `number` | DEFAULT 5, CHECK [1, 90] | Длительность короткого отдыха (мин) |
| `longBreakDuration` | `number` | DEFAULT 15, CHECK [1, 90] | Длительность длинного перерыва (мин) |
| `autoStart` | `boolean` | DEFAULT false | Автостарт следующего интервала |
| `currentPhase` | `'work' \| 'shortBreak' \| 'longBreak'` | DEFAULT 'work' | Текущая фаза таймера |
| `pomodoroCount` | `number` | DEFAULT 0, CHECK [0, 3] | Счётчик завершённых помодоро в серии (0-based) |
| `timeRemaining` | `number` | DEFAULT workDuration * 60 | Оставшееся время (секунды) |
| `isRunning` | `boolean` | DEFAULT false | Таймер запущен / на паузе |
| `startedAt` | `number \| null` | DEFAULT null | `Date.now()` момента последнего старта (для delta-расчёта) |
| `hasInteracted` | `boolean` | DEFAULT false | Пользователь выполнил первое взаимодействие (разблокировка audio/notification) |

**Инварианты:**
- `workDuration`, `shortBreakDuration`, `longBreakDuration` ∈ [1, 90]
- `pomodoroCount` ∈ [0, 3]; при значении 3 → завершение следующего рабочего цикла → `longBreak`
- `timeRemaining` ∈ [0, phase_duration * 60]
- При невалидных данных в localStorage → fallback на значения по умолчанию (REQ-14)

## Потоки

Все потоки обрабатываются в браузере. Пользователь взаимодействует с компонентами React, которые вызывают экшены Zustand store (`timerStore.ts`). Store обновляет состояние, Zustand persist автоматически сериализует в localStorage. Хуки (`useTimer.ts`, `usePageVisibility.ts`, `useNotifications.ts`) подписываются на store и управляют браузерными APIs.

**Как добавить новый функционал:** новая бизнес-логика → экшен в `timerStore.ts` + утилита в `utils/`; новый UI-элемент → компонент в `components/` с подпиской на store через `useTimerStore`.

### Старт таймера (REQ-1, REQ-15, REQ-16)

```
1. Пользователь → TimerControls: нажатие "Старт"
2. TimerControls → timerStore: вызов экшена start()
3. timerStore: если !hasInteracted → запросить разрешение Notification API, установить hasInteracted = true
4. timerStore: записать startedAt = Date.now(), isRunning = true
5. useTimer → setInterval(1000): каждый тик вычислять timeRemaining = Math.ceil((endTime - Date.now()) / 1000)
6. useTimer → document.title: обновить "MM:SS — Pomodoro" (REQ-8)
7. timerStore → localStorage: Zustand persist сериализует состояние
```

### Завершение интервала (REQ-2, REQ-3, REQ-10)

```
1. useTimer: timeRemaining достигает 0
2. useNotifications: показать browser notification (если granted) — всегда независимо от hasInteracted
3. HTML <audio>: воспроизвести звук — только если hasInteracted (REQ-16)
4. phaseTransition.ts → timerStore: определить следующую фазу:
   - phase=work: pomodoroCount += 1; если pomodoroCount === 4 → pomodoroCount = 0, longBreak; иначе shortBreak
   - phase=shortBreak|longBreak: phase = work
5. timerStore: если autoStart → стартовать следующий интервал; иначе isRunning = false
6. timerStore → localStorage: Zustand persist сериализует состояние
```

### Пауза / продолжение (REQ-4)

```
1. Пользователь → TimerControls: нажатие "Пауза"
2. timerStore: зафиксировать timeRemaining, isRunning = false, startedAt = null, очистить интервал
3. Пользователь → TimerControls: нажатие "Продолжить"
4. timerStore: вычислить endTime = Date.now() + timeRemaining * 1000, startedAt = Date.now(), isRunning = true
5. useTimer → setInterval(1000): возобновить тики
```

### Сброс (REQ-6)

```
1. Пользователь → TimerControls: нажатие "Сброс"
2. timerStore: восстановить timeRemaining = длительность текущей фазы × 60, isRunning = false, startedAt = null
3. Фаза и счётчик помодоро не меняются
```

### Пропуск интервала (REQ-9)

```
1. Пользователь → TimerControls: нажатие "Пропуск"
2. phaseTransition.ts → timerStore: немедленно перейти к следующей фазе по логике завершения
3. Счётчик помодоро увеличивается только при пропуске рабочего интервала
```

### Обработка скрытой вкладки (REQ-11)

```
1. usePageVisibility: visibilitychange → hidden: зафиксировать startedAt, продолжать (Date-based расчёт не требует активного таймера)
2. usePageVisibility: visibilitychange → visible:
   - elapsed = Date.now() - startedAt
   - timeRemaining = totalDuration - elapsed
   - если timeRemaining ≤ 0 → выполнить завершение интервала
```

### Восстановление при перезагрузке (REQ-12)

```
1. App монтируется: Zustand persist десериализует состояние из localStorage
2. timerStore: если isRunning = true и startedAt ≠ null:
   - elapsed = Math.floor((Date.now() - startedAt) / 1000)
   - timeRemaining = timeRemaining_from_store - elapsed
   - если timeRemaining ≤ 0 → выполнить завершение интервала
   - обновить startedAt = Date.now()
3. timerStore: невалидные поля → значения по умолчанию (REQ-14)
```

### Сброс настроек к дефолтам (REQ-17)

```
1. Пользователь → SettingsPanel: нажатие "Сбросить настройки"
2. timerStore: установить workDuration = 25, shortBreakDuration = 5, longBreakDuration = 15, autoStart = false
3. timerStore → localStorage: Zustand persist сохраняет
4. Новые значения применяются к следующему интервалу (не к текущему)
```

### Изменение настроек (REQ-5, REQ-7, REQ-13)

```
1. Пользователь → SettingsPanel: ввод нового значения длительности
2. validateDuration.ts: валидация [1, 90]; при ошибке → сообщение, значение не применяется
3. timerStore: обновить workDuration/shortBreakDuration/longBreakDuration/autoStart
4. timerStore → localStorage: Zustand persist сохраняет
5. Новые значения применяются только к следующему интервалу (не к текущему)
```

## Code Map

### Tech Stack

| Технология | Версия | Назначение | Стандарт |
|-----------|--------|-----------|---------|
| React | 18 | UI-фреймворк | [standard-react.md](../.technologies/standard-react.md) |
| TypeScript | 5 | Типизация | [standard-typescript.md](../.technologies/standard-typescript.md) |
| Tailwind CSS | 4 | Стилизация | [standard-tailwind-css.md](../.technologies/standard-tailwind-css.md) |
| Vite | 5 | Сборщик | — |
| Zustand | 4 | Управление состоянием + persist | — |
| HTML `<audio>` | — | Звуковые уведомления | — |
| Vitest | 1 | Тестирование | — |
| Notification API | — | Браузерные уведомления | — |
| Page Visibility API | — | Отслеживание видимости вкладки | — |

### Пакеты

Код организован по слоям: точка входа → компоненты UI → хуки (браузерные APIs) → store (состояние) → утилиты (чистые функции) → типы. Каждый слой независим от вышестоящего.

| Пакет | Назначение | Ключевые модули |
|-------|-----------|----------------|
| `pomodoro-timer/app` | Точка входа и корневой компонент | `main.tsx`, `App.tsx` |
| `pomodoro-timer/store` | Zustand store + persist | `timerStore.ts` |
| `pomodoro-timer/hooks` | Браузерные APIs | `useTimer.ts`, `usePageVisibility.ts`, `useNotifications.ts` |
| `pomodoro-timer/components/timer-display` | Отображение MM:SS, фазы, счётчика | `TimerDisplay.tsx` |
| `pomodoro-timer/components/timer-controls` | Кнопки управления | `TimerControls.tsx` |
| `pomodoro-timer/components/settings-panel` | Панель настроек | `SettingsPanel.tsx` |
| `pomodoro-timer/utils` | Чистые утилиты | `formatTime.ts`, `validateDuration.ts`, `phaseTransition.ts` |
| `pomodoro-timer/types` | TypeScript типы | `timer.ts` |
| `pomodoro-timer/styles` | Глобальные стили | `globals.css` |
| `pomodoro-timer/assets` | Статические ресурсы | `notification.mp3` |

### Точки входа

- SPA: `src/pomodoro-timer/app/main.tsx` — `ReactDOM.createRoot`
- Конфигурация Vite: `src/pomodoro-timer/vite.config.ts`
- Entry HTML: `src/pomodoro-timer/index.html`

### Внутренние зависимости

```
app → components → hooks → store → utils
app → components → store
hooks → store
components/timer-display → types
components/timer-controls → types
components/settings-panel → types
store → types
utils → types
```

**Как добавить новый функционал:**
- Новый UI-элемент → создать компонент в `components/{name}/`, подключить к store через `useTimerStore` из `store/timerStore.ts`
- Новое поле состояния → добавить в `TimerState` в `types/timer.ts`, добавить в store `store/timerStore.ts`, добавить инвариант в Data Model
- Новая чистая логика → добавить утилиту в `utils/`, покрыть тестами Vitest без мокирования store

### Makefile таргеты

| Таргет | Команда | Описание |
|--------|---------|----------|
| test | `make test-pomodoro-timer` | Unit + integration тесты сервиса |
| lint | `make lint-pomodoro-timer` | Линтинг кода сервиса |

## Зависимости

*Сервис не имеет зависимостей от других сервисов.* Standalone SPA — не вызывает и не предоставляет API другим сервисам. Все зависимости — npm-пакеты (React, Zustand, Tailwind) и browser-native APIs.

## Доменная модель

Сервис реализует домен управления помодоро-сессией. Основная бизнес-сущность — агрегат `Timer`, управляющий жизненным циклом интервалов. Жизненный цикл: `idle` → `running` → `paused` → `running` → `completed` → `idle`.

### Агрегаты

| Агрегат | Описание |
|---------|----------|
| `Timer` | Корневой агрегат. Управляет жизненным циклом помодоро-сессии: currentPhase, pomodoroCount, timeRemaining, isRunning, startedAt, hasInteracted. Жизненный цикл: idle → running → paused → running → completed → idle |
| `TimerSettings` | Value Object. Пользовательские настройки: workDuration, shortBreakDuration, longBreakDuration, autoStart |

### Инварианты

- `workDuration`, `shortBreakDuration`, `longBreakDuration` ∈ [1, 90]
- `pomodoroCount` ∈ [0, 3]; при значении 3 → завершение следующего рабочего цикла → `longBreak`
- Переход фаз: `work` → `shortBreak` (1–3 помодоро) / `longBreak` (4-е помодоро) → `work`
- `pomodoroCount` увеличивается только при завершении или пропуске фазы `work`
- После `longBreak` счётчик обнуляется (REQ-10)
- Настройки применяются только к следующему интервалу (REQ-5)
- При невалидных данных в localStorage → fallback на дефолты (REQ-14)

### Доменные события

| Событие | Описание |
|---------|----------|
| `IntervalCompleted` | `timeRemaining` → 0 → звук + browser notification + переход фазы |
| `IntervalSkipped` | нажатие "Пропуск" → переход фазы; счётчик увеличивается только если текущая фаза `work` |
| `TimerReset` | нажатие "Сброс" → восстановление `timeRemaining` текущей фазы; фаза и счётчик не меняются |
| `SettingsApplied` | сохранение настроек → persist в localStorage |

## Границы автономии LLM

- **Свободно:** структура компонентов (разбивка, пропсы) в рамках Code Map; Tailwind-классы и визуальный дизайн с семантическими токенами из `tailwind.config.ts`; именование переменных и функций в рамках TypeScript/React стандартов; алгоритм Date-based delta расчёта через `Date.now()` как описано в § 4 Потоки; структура Zustand store (разбивка на slice)
- **Флаг:** добавление новых фаз таймера (меняет логику чередования); изменение диапазона валидации (зафиксировано в REQ-13); добавление звуков на разные события (только один аудиофайл `notification.mp3` по дизайну)
- **CONFLICT:** изменение ключа localStorage `pomodoro-timer-store` (ломает восстановление данных существующих пользователей); изменение схемы persist (переименование полей невалидирует существующие данные); добавление сетевых запросов или бэкенда (противоречит архитектурному решению "без бэкенда"); изменение логики счётчика помодоро (затрагивает REQ-9, REQ-10, бизнес-логику)

## Planned Changes

<!-- chain: 0002-pomodoro-timer -->
Из Design 0002: создание нового сервиса `pomodoro-timer` с нуля.

ADDED:
- § 1 Назначение — standalone SPA, управление жизненным циклом помодоро-таймера
- § 2 API контракты — нет HTTP API, только browser-native APIs (Notification API, Page Visibility API, localStorage)
- § 3 Data Model — Zustand store (persisted), ключ `pomodoro-timer-store`, схема 10 полей
- § 4 Потоки — 9 сценариев: старт, завершение интервала, пауза/продолжение, сброс, пропуск интервала, обработка скрытой вкладки, восстановление при перезагрузке, сброс настроек к дефолтам, изменение настроек
- § 5 Code Map — стек React 18 / TypeScript 5 / Tailwind CSS 4 / Vite 5 / Zustand 4, структура модулей `src/pomodoro-timer/`
- § 6 Зависимости — нет межсервисных зависимостей, standalone
- § 7 Доменная модель — агрегат `Timer`, Value Object `TimerSettings`, 4 доменных события
- § 8 Границы автономии LLM — 5 свободных областей, 3 флага, 4 CONFLICT
<!-- /chain: 0002-pomodoro-timer -->

## Changelog

- **Создание сервиса** | DONE 2026-04-02 — первоначальная документация на основе Design 0002-pomodoro-timer.
