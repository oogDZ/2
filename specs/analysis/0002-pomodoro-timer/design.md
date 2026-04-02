---
description: Помодоро таймер — простое standalone веб-приложение для личного управления временем по технике Pomodoro. Таймер с настраиваемыми интервалами работы и отдыха, звуковые и визуальные уведомления. Без бэкенда, данные в localStorage. — проектирование распределения ответственностей между сервисами.
standard: specs/.instructions/analysis/design/standard-design.md
standard-version: v2.1
index: specs/analysis/README.md
parent: discussion.md
children: []
status: RUNNING
milestone: v0.1.0
docs-synced: true
---

# 0002: Pomodoro timer — Design

## Резюме

**Scope:** Новое standalone веб-приложение — помодоро таймер. Один фронтенд-сервис (SPA), без бэкенда, без межсервисных взаимодействий. Все данные хранятся в localStorage. Сервис создаётся с нуля.

**Затронутые сервисы:** 1 сервис — `pomodoro-timer` (новый, тип: основной). Других сервисов не затрагивает.

**Ключевые архитектурные решения:**

- Zustand с persist middleware — единственное хранилище состояния таймера и настроек. Выбран вместо нативного `useState`/`useReducer` + `localStorage` из-за встроенной персистентности, централизованной логики и чистоты компонентов.
- HTML `<audio>` + аудиофайл в `assets/` — звуковые уведомления без внешних зависимостей. Браузерные ограничения автовоспроизведения обходятся через флаг `hasInteracted` (REQ-16).
- Page Visibility API + `Date`-based отсчёт — таймер не теряет время при скрытой вкладке (REQ-11). Используется `visibilitychange` с вычислением delta через `Date.now()`, а не `setInterval`-счётчик.
- Notification API запрашивается при первом взаимодействии пользователя (REQ-15), не при загрузке страницы.
- Восстановление из localStorage при перезагрузке (REQ-12, REQ-14): Zustand persist десериализует состояние при монтировании, fallback на дефолты при невалидных данных.

**Маппинг требований на SVC-1:**

| REQ | Фича | SVC-1 (pomodoro-timer) |
|-----|------|------------------------|
| REQ-1 | F-1 | Таймер обратного отсчёта MM:SS |
| REQ-2 | F-1, F-2 | Логика чередования интервалов + автостарт |
| REQ-3 | F-3 | HTML audio + Notification API |
| REQ-4 | F-4 | Пауза / продолжение |
| REQ-5 | F-5 | Настройки с persist в localStorage |
| REQ-6 | F-4 | Сброс к началу текущего интервала |
| REQ-7 | F-5 | Автостарт с persist в localStorage |
| REQ-8 | F-1 | document.title обновляется в реальном времени |
| REQ-9 | F-4 | Пропуск интервала со счётчиком |
| REQ-10 | F-1, F-2 | Сброс счётчика после длинного перерыва |
| REQ-11 | F-1, F-4 | Page Visibility API + Date-based delta |
| REQ-12 | F-1 | Восстановление состояния из localStorage |
| REQ-13 | F-5 | Валидация диапазона 1–90 минут |
| REQ-14 | F-5 | Fallback на дефолты при невалидных данных |
| REQ-15 | F-3 | Запрос разрешения notification при первом действии |
| REQ-16 | F-3 | Флаг hasInteracted для разблокировки audio |
| REQ-17 | F-5 | Кнопка сброса настроек к дефолтам |

**Блоки взаимодействия (INT-N):** Отсутствуют. Приложение standalone, без внешних API-вызовов.

**Системные тест-сценарии (STS-N):** Отсутствуют. Нет межсервисных взаимодействий — системные e2e/integration тесты не применимы. Unit и integration тесты компонентов — в Plan Tests.

## Выбор технологий

### Язык (scope: pomodoro-timer)

**TypeScript 5:** безальтернативен — стандарт проекта ([standard-typescript.md](/specs/docs/.technologies/standard-typescript.md)).

**Выбрано:** TypeScript 5

---

### UI-фреймворк (scope: pomodoro-timer)

**React 18:** безальтернативен — стандарт проекта ([standard-react.md](/specs/docs/.technologies/standard-react.md)).

**Выбрано:** React 18

---

### Сборщик (scope: pomodoro-timer)

**Vite 5:** безальтернативен — стандарт проекта (указан в standard-react.md).

**Выбрано:** Vite 5

---

### CSS-фреймворк (scope: pomodoro-timer)

**Tailwind CSS 4:** безальтернативен — стандарт проекта ([standard-tailwind-css.md](/specs/docs/.technologies/standard-tailwind-css.md)).

**Выбрано:** Tailwind CSS 4

---

### Управление состоянием (scope: pomodoro-timer)

| Критерий | Zustand 4 + persist | useState + useReducer + localStorage | Jotai 2 |
|----------|--------------------|------------------------------------|---------|
| (1) Соответствие задаче | ★★★★★ (5) | ★★★☆☆ (3) | ★★★★☆ (4) |
| (2) Экосистема | ★★★★☆ (4) | ★★★★★ (5) | ★★★☆☆ (3) |
| (3) Производительность | ★★★★★ (5) | ★★★★☆ (4) | ★★★★★ (5) |
| (4) DX | ★★★★★ (5) | ★★★☆☆ (3) | ★★★★☆ (4) |
| (5) Качество кода LLM | ★★★★☆ (4) | ★★★★★ (5) | ★★★☆☆ (3) |
| (6) Покрытие в обучении LLM | ★★★★☆ (4) | ★★★★★ (5) | ★★★☆☆ (3) |
| (7) Долгосрочная поддержка | ★★★★☆ (4) | ★★★★★ (5) | ★★★☆☆ (3) |
| **Итого** | **31** | **30** | **25** |

**Рекомендация:** Zustand 4 + persist — встроенная персистентность в localStorage через middleware устраняет ручной `JSON.stringify`/`JSON.parse` + `useEffect` sync. Централизованная логика таймера (состояние + экшены) в одном store чище разрозненного `useReducer`. Уже используется в стандарте проекта (standard-react.md).

**Выбрано:** Zustand 4 + persist middleware (указано пользователем)

---

### Звуковые уведомления (scope: pomodoro-timer)

| Критерий | HTML `<audio>` + файл в assets | Web Audio API | Howler.js |
|----------|-------------------------------|--------------|-----------|
| (1) Соответствие задаче | ★★★★☆ (4) | ★★★☆☆ (3) | ★★★★★ (5) |
| (2) Экосистема | ★★★★★ (5) | ★★★★★ (5) | ★★★☆☆ (3) |
| (3) Производительность | ★★★★☆ (4) | ★★★★★ (5) | ★★★★☆ (4) |
| (4) DX | ★★★★★ (5) | ★★☆☆☆ (2) | ★★★★☆ (4) |
| (5) Качество кода LLM | ★★★★★ (5) | ★★★★☆ (4) | ★★★☆☆ (3) |
| (6) Покрытие в обучении LLM | ★★★★★ (5) | ★★★★☆ (4) | ★★★☆☆ (3) |
| (7) Долгосрочная поддержка | ★★★★★ (5) | ★★★★★ (5) | ★★★☆☆ (3) |
| **Итого** | **33** | **28** | **25** |

**Рекомендация:** HTML `<audio>` + аудиофайл в assets — нулевые зависимости, нативная поддержка всеми браузерами, достаточно для простого звукового сигнала. Web Audio API избыточен для одного звука. Howler.js — лишняя зависимость.

**Выбрано:** HTML `<audio>` + аудиофайл в assets (указано пользователем)

---

### Тестирование (scope: pomodoro-timer)

**Vitest 1:** безальтернативен — стандарт проекта (указан в standard-react.md), нативная интеграция с Vite.

**Выбрано:** Vitest 1

---

### Browser APIs (scope: pomodoro-timer)

**Notification API + Page Visibility API:** безальтернативны — нативные Web APIs, других вариантов нет.

**Выбрано:** Notification API (browser notifications) + Page Visibility API (`document.visibilityState`)

## SVC-1: pomodoro-timer

**Тип:** новый — единственный сервис системы, реализует полный цикл помодоро-техники: обратный отсчёт рабочих и отдыховых интервалов с автоматическим чередованием, счётчик серий (1/4...4/4) с длинным перерывом после 4 помодоро, звуковые и визуальные уведомления при завершении интервала, управление таймером (старт, пауза, сброс, пропуск) и настройки длительностей с валидацией. Все данные хранятся в localStorage через Zustand persist, без сетевых запросов. Стек: React 18, TypeScript 5, Tailwind CSS 4, Vite 5, Zustand 4 (persist middleware), HTML `<audio>`, Vitest 1, Notification API, Page Visibility API. **Решение:** добавлен (новый сервис).

### 1. Назначение

Сервис `pomodoro-timer` создаётся с нуля как единственный модуль системы. Зона ответственности: управление жизненным циклом помодоро-таймера — обратный отсчёт, чередование интервалов (работа → короткий отдых → длинный перерыв после 4 помодоро), хранение состояния и пользовательских настроек в localStorage, генерация звуковых и браузерных уведомлений при завершении интервала, корректная работа при скрытой вкладке.

Сервис не имеет серверной части — все вычисления выполняются в браузере. Внешних API не вызывает, с другими сервисами не взаимодействует.

### 2. API контракты

**ADDED:** Сервис является SPA и не предоставляет HTTP API. Используются только browser-native APIs: Notification API (REQ-15), Page Visibility API (REQ-11), localStorage (REQ-5, REQ-7, REQ-12, REQ-14).

### 3. Data Model

**ADDED: Zustand store (persisted to localStorage)**

Ключ localStorage: `pomodoro-timer-store`

Схема персистентного состояния (сериализуется через `zustand/middleware/persist`):

| Поле | Тип TypeScript | Значение по умолчанию | Описание |
|------|---------------|----------------------|----------|
| `workDuration` | `number` | `25` | Длительность рабочего интервала (мин, 1–90) |
| `shortBreakDuration` | `number` | `5` | Длительность короткого отдыха (мин, 1–90) |
| `longBreakDuration` | `number` | `15` | Длительность длинного перерыва (мин, 1–90) |
| `autoStart` | `boolean` | `false` | Автостарт следующего интервала |
| `currentPhase` | `'work' \| 'shortBreak' \| 'longBreak'` | `'work'` | Текущая фаза таймера |
| `pomodoroCount` | `number` | `0` | Счётчик завершённых помодоро в текущей серии (0–3) |
| `timeRemaining` | `number` | `workDuration * 60` | Оставшееся время в секундах |
| `isRunning` | `boolean` | `false` | Таймер запущен / на паузе |
| `startedAt` | `number \| null` | `null` | `Date.now()` момента последнего старта (для delta-расчёта) |
| `hasInteracted` | `boolean` | `false` | Пользователь выполнил первое взаимодействие (разблокировка audio/notification) |

Инварианты:
- `workDuration`, `shortBreakDuration`, `longBreakDuration` ∈ [1, 90]
- `pomodoroCount` ∈ [0, 3]; при значении 3 → завершение следующего рабочего цикла → `longBreak`
- `timeRemaining` ∈ [0, phase_duration * 60]
- При невалидных данных в localStorage → fallback на значения по умолчанию (REQ-14)

### 4. Потоки

**ADDED: Старт таймера (REQ-1, REQ-15, REQ-16)**

1. Пользователь нажимает "Старт".
2. Если `!hasInteracted`: запросить разрешение Notification API, установить `hasInteracted = true`.
3. Записать `startedAt = Date.now()`, `isRunning = true`.
4. Вычислить `endTime = Date.now() + timeRemaining * 1000`. Запустить `setInterval(1000)` — каждую секунду вычислять `timeRemaining = Math.ceil((endTime - Date.now()) / 1000)` (Date-based delta).
5. Обновлять `document.title` = `"MM:SS — Pomodoro"` (REQ-8).

**ADDED: Завершение интервала (REQ-2, REQ-3, REQ-10)**

1. `timeRemaining` достигает 0.
2. Показать browser notification (если разрешение granted) — **всегда**, независимо от `hasInteracted` (REQ-16: визуальное уведомление отображается независимо от звука).
3. Воспроизвести звук (HTML `<audio>`) — **только если `hasInteracted`** (REQ-16: браузер блокирует автовоспроизведение до первого взаимодействия).
4. Определить следующую фазу:
   - Если текущая фаза `work`: `pomodoroCount += 1`. Если `pomodoroCount === 4` → `pomodoroCount = 0`, следующая фаза `longBreak`, иначе `shortBreak`. Примечание: store хранит 0-based (0–3), UI отображает 1-based (1/4...4/4) через `pomodoroCount + 1`.
   - Если текущая фаза `shortBreak` или `longBreak` → фаза `work`.
5. Если `autoStart` → сразу стартовать следующий интервал. Иначе → `isRunning = false`, ждать нажатия "Старт".

**ADDED: Пауза / продолжение (REQ-4)**

1. Нажатие "Пауза": зафиксировать `timeRemaining` на текущем значении, `isRunning = false`, `startedAt = null`, очистить интервал.
2. Нажатие "Продолжить": вычислить `endTime = Date.now() + timeRemaining * 1000`, установить `startedAt = Date.now()`, `isRunning = true`, запустить интервал. Формула тика аналогична старту: `timeRemaining = Math.ceil((endTime - Date.now()) / 1000)`.

**ADDED: Сброс (REQ-6)**

1. Нажатие "Сброс": восстановить `timeRemaining` = длительность текущей фазы × 60, `isRunning = false`, `startedAt = null`. Фаза и счётчик не меняются.

**ADDED: Пропуск интервала (REQ-9)**

1. Нажатие "Пропуск": немедленно перейти к следующей фазе по логике завершения. Счётчик помодоро увеличивается только при пропуске рабочего интервала.

**ADDED: Обработка скрытой вкладки (REQ-11)**

1. `visibilitychange` → `document.visibilityState === 'hidden'`: зафиксировать `startedAt` и продолжать (Date-based расчёт не требует работы таймера). setInterval может быть заторможен браузером.
2. `visibilitychange` → `document.visibilityState === 'visible'`: пересчитать `timeRemaining` через Date-based delta: `elapsed = Date.now() - startedAt`, `timeRemaining = totalDuration - elapsed`. Если `timeRemaining ≤ 0` — выполнить завершение интервала. Примечание: `startedAt` из store (§ 3), дополнительные переменные не требуются — вся точность достигается через `Date.now() - startedAt`.

**ADDED: Восстановление при перезагрузке (REQ-12)**

1. Zustand persist десериализует состояние из localStorage при монтировании.
2. Если `isRunning = true` и `startedAt ≠ null`: вычислить `elapsed = Math.floor((Date.now() - startedAt) / 1000)`, `timeRemaining = timeRemaining_from_store - elapsed`. Если `timeRemaining ≤ 0` — выполнить завершение интервала. Обновить `startedAt = Date.now()` для нового отсчёта.
3. Fallback: невалидные поля → значения по умолчанию (REQ-14).

**ADDED: Сброс настроек к дефолтам (REQ-17)**

1. Пользователь нажимает "Сбросить настройки".
2. Установить `workDuration = 25`, `shortBreakDuration = 5`, `longBreakDuration = 15`, `autoStart = false`.
3. Zustand persist автоматически сохраняет в localStorage.
4. Новые значения применяются к следующему интервалу (не к текущему).

**ADDED: Изменение настроек (REQ-5, REQ-7, REQ-13)**

1. Пользователь вводит новое значение длительности → валидация [1, 90]. При ошибке — сообщение об ошибке, значение не применяется.
2. Новые значения применяются только к следующему интервалу (не к текущему запущенному или поставленному на паузу).
3. Zustand persist автоматически сохраняет в localStorage.

### 5. Code Map

#### Tech Stack

| Технология | Версия | Назначение |
|-----------|--------|-----------|
| React | 18 | UI-фреймворк (→ Выбор технологий: UI-фреймворк) |
| TypeScript | 5 | Типизация (→ Выбор технологий: Язык) |
| Tailwind CSS | 4 | Стилизация (→ Выбор технологий: CSS-фреймворк) |
| Vite | 5 | Сборщик (→ Выбор технологий: Сборщик) |
| Zustand | 4 | Управление состоянием + persist (→ Выбор технологий: Управление состоянием) |
| HTML `<audio>` | — | Звуковые уведомления (→ Выбор технологий: Звуковые уведомления) |
| Vitest | 1 | Тестирование (→ Выбор технологий: Тестирование) |
| Notification API | — | Браузерные уведомления (→ Выбор технологий: Browser APIs) |
| Page Visibility API | — | Отслеживание видимости вкладки (→ Выбор технологий: Browser APIs) |

**ADDED: Структура модулей**

```
src/pomodoro-timer/
├── index.html                          # Entry HTML (Vite dev server)
├── vite.config.ts                      # Конфигурация Vite (alias @, react plugin)
├── tailwind.config.ts                  # Семантическая палитра, z-index, тени
├── postcss.config.js                   # PostCSS: tailwindcss, autoprefixer
├── tsconfig.json                       # strict: true, target: ES2022
├── app/
│   ├── main.tsx                        # Точка входа: ReactDOM.createRoot
│   └── App.tsx                         # Корневой компонент (Timer + Settings layout)
├── styles/
│   └── globals.css                     # @tailwind base/components/utilities, CSS-переменные
├── store/
│   └── timerStore.ts                   # Zustand store + persist: TimerState, TimerActions
├── hooks/
│   ├── useTimer.ts                     # Хук управления таймером (setInterval, cleanup)
│   ├── usePageVisibility.ts            # Хук Page Visibility API (visibilitychange)
│   └── useNotifications.ts             # Хук Notification API (запрос разрешения, отправка)
├── components/
│   ├── timer-display/
│   │   └── TimerDisplay.tsx            # Отображение MM:SS + фаза + счётчик помодоро
│   ├── timer-controls/
│   │   └── TimerControls.tsx           # Кнопки: старт/пауза, сброс, пропуск
│   └── settings-panel/
│       └── SettingsPanel.tsx           # Панель настроек: длительности + автостарт
├── utils/
│   ├── formatTime.ts                   # Форматирование секунд → MM:SS
│   ├── validateDuration.ts             # Валидация диапазона 1–90 минут
│   └── phaseTransition.ts              # Логика перехода между фазами
├── types/
│   └── timer.ts                        # TimerPhase, TimerState, TimerActions
└── assets/
    └── notification.mp3                # Звуковой сигнал завершения интервала
```

### 6. Зависимости

**ADDED:** Standalone SPA — нет внешних сервисных зависимостей. Не вызывает и не предоставляет API другим сервисам. Все зависимости — npm-пакеты (React, Zustand, Tailwind) и browser-native APIs.

### 7. Доменная модель

**ADDED: Агрегат `Timer`**

Корневой агрегат, управляет жизненным циклом помодоро-сессии.

| Поле | Тип | Описание |
|------|-----|----------|
| `currentPhase` | `TimerPhase` | Текущая фаза: `'work' \| 'shortBreak' \| 'longBreak'` |
| `pomodoroCount` | `number` | Количество завершённых помодоро в серии (0–3) |
| `timeRemaining` | `number` | Оставшееся время (секунды) |
| `isRunning` | `boolean` | Статус таймера |
| `startedAt` | `number \| null` | `Date.now()` момента последнего старта (для delta-расчёта) |
| `hasInteracted` | `boolean` | Первое взаимодействие пользователя (разблокировка audio/notification) |

Инварианты агрегата:
- Переход фаз: `work` → `shortBreak` (1–3 помодоро) / `longBreak` (4-е помодоро) → `work`
- `pomodoroCount` увеличивается только при завершении или пропуске фазы `work`
- После `longBreak` счётчик обнуляется (REQ-10)
- Настройки применяются только к следующему интервалу (REQ-5)

**ADDED: Value Object `TimerSettings`**

| Поле | Тип | Ограничение |
|------|-----|-------------|
| `workDuration` | `number` | [1, 90] минут |
| `shortBreakDuration` | `number` | [1, 90] минут |
| `longBreakDuration` | `number` | [1, 90] минут |
| `autoStart` | `boolean` | — |

**ADDED: Доменные события**

| Событие | Когда | Эффект |
|---------|-------|--------|
| `IntervalCompleted` | `timeRemaining` → 0 | Звук + notification + переход фазы |
| `IntervalSkipped` | нажатие "Пропуск" | Переход фазы, счётчик если `work` |
| `TimerReset` | нажатие "Сброс" | Восстановление `timeRemaining` текущей фазы |
| `SettingsApplied` | сохранение настроек | Persist в localStorage |

### 8. Границы автономии LLM

| Область | Уровень | Описание |
|---------|---------|----------|
| Структура компонентов (разбивка, пропсы) | Свободно | LLM выбирает детальную декомпозицию в рамках Code Map |
| Tailwind-классы и визуальный дизайн | Свободно | Семантические токены из `tailwind.config.ts`, стандарт Tailwind |
| Именование переменных и функций | Свободно | В рамках конвенций TypeScript/React стандартов |
| Алгоритм Date-based delta расчёта | Свободно | Реализовать через `Date.now()` как описано в § 4 |
| Структура Zustand store (разбивка на slice) | Свободно | Один store или несколько — на усмотрение LLM |
| Добавление новых фаз таймера | Флаг | Требует согласования, меняет логику чередования |
| Изменение диапазона валидации (не 1–90) | Флаг | Зафиксировано в REQ-13, требует согласования |
| Добавление звуков на разные события | Флаг | Только один аудиофайл (notification.mp3) по дизайну |
| Изменение ключа localStorage | CONFLICT | Ломает восстановление данных существующих пользователей |
| Изменение схемы persist (переименование полей) | CONFLICT | Невалидирует существующие данные пользователей |
| Добавление сетевых запросов или бэкенда | CONFLICT | Противоречит архитектурному решению "без бэкенда" |
| Изменение логики счётчика помодоро | CONFLICT | Затрагивает REQ-9, REQ-10, бизнес-логику |

### 9. Решения по реализации

- **Date-based delta вместо setInterval-счётчика:** При старте/resume вычисляется `endTime = Date.now() + timeRemaining * 1000`. При каждом тике `timeRemaining = Math.ceil((endTime - Date.now()) / 1000)`. setInterval может дрейфовать и терять тики при скрытой вкладке, заморозке CPU. Такой подход устраняет накопленную погрешность. Формула единая для fresh start и resume. — WHY: критерий успеха требует точность < 1 секунды за 25 мин (Discussion).

- **Один Zustand store (`timerStore.ts`) для состояния и настроек:** Состояние таймера (`isRunning`, `timeRemaining`, `currentPhase`, `pomodoroCount`) и настройки (`workDuration`, `shortBreakDuration`, `longBreakDuration`, `autoStart`) хранятся в одном store с persist. Разбивка на два store (`timerStore` + `settingsStore`) избыточна — они тесно связаны (изменение настроек влияет на поведение таймера). — WHY: единая точка сброса состояния, атомарная персистентность.

- **`hasInteracted` как флаг разблокировки audio/notification:** Браузерная политика автовоспроизведения запрещает audio без взаимодействия. Флаг `hasInteracted` устанавливается при первом нажатии "Старт" — в этот момент вызывается `Notification.requestPermission()` и разблокируется `audioEl.play()`. — WHY: выполнить REQ-15 и REQ-16 без обходных решений, соответствие браузерным стандартам.

- **`phaseTransition.ts` как чистая функция:** Логика определения следующей фазы (`nextPhase(current, pomodoroCount) → {phase, newCount}`) вынесена в чистую утилиту без зависимости от React/Zustand. — WHY: критическая бизнес-логика изолирована от UI — можно проверять поведение без рендеринга компонентов и без мокирования store.

- **Семантическая палитра Tailwind (не дефолтные цвета):** Конфиг определяет токены `primary`, `surface`, `muted`, `destructive` в `tailwind.config.ts`. Компоненты используют только семантические классы. — WHY: стандарт Tailwind CSS проекта запрещает дефолтные цвета (`indigo-500`, `blue-600`), предотвращает AI-вид интерфейса.

- **`notification.mp3` в `assets/` (не Web Audio API, не CDN):** Один аудиофайл упакован в бандл Vite. Нет внешних зависимостей, нет runtime-загрузки, работает offline. Web Audio API избыточен для одного звука. — WHY: нулевые зависимости, простота, соответствует выбору HTML `<audio>` из "Выбор технологий".

## Системные тест-сценарии

*Системных тест-сценариев нет.*

## Предложения

_Все предложения обработаны._
