---
description: Помодоро таймер — простое standalone веб-приложение для личного управления временем по технике Pomodoro. Таймер с настраиваемыми интервалами работы и отдыха, звуковые и визуальные уведомления. Без бэкенда, данные в localStorage. — проектирование распределения ответственностей между сервисами. — план тестов.
standard: specs/.instructions/analysis/plan-test/standard-plan-test.md
standard-version: v1.4
index: specs/analysis/README.md
parent: design.md
children: []
status: RUNNING
milestone: v0.1.0
---

# 0002: Pomodoro timer — Plan Tests

## Резюме

**Scope:** 1 сервис (`pomodoro-timer`) — standalone SPA без бэкенда и межсервисных взаимодействий. Итого 35 TC-N: 35 per-service (SVC-1), 0 системных. Все 17 REQ-N (REQ-1..REQ-17) покрыты. STS-N отсутствуют (Design § Системные тест-сценарии).

**Покрытие:** REQ-1..REQ-17 — 17 из 17 покрыты. STS-N — отсутствуют в Design, покрытие не применимо.

**Применимые типы тестов:** unit, integration, e2e.

**Неприменимые типы тестов:**
- **load** — не применим: приложение является standalone SPA без сервера и без SLA на пропускную способность. Нет HTTP-эндпоинтов, нет конкурентных запросов — нагрузочное тестирование лишено смысла.
- **smoke** — не применим: приложение не деплоится на staging/prod как сервис с health-эндпоинтами. Нет `GET /health` — smoke-проверка после деплоя невозможна в стандартном смысле.

**Ключевые тестовые решения (отличия от `specs/docs/.system/testing.md`):**
- `testing.md` описывает стратегию для бэкенд-микросервисов (pytest, factory_boy, PostgreSQL, AMQP). Для standalone SPA стек иной: Vitest 1 + React Testing Library + jsdom.
- **Unit:** чистые функции (`formatTime`, `validateDuration`, `phaseTransition`) и Zustand store тестируются в изоляции с виртуальным DOM (jsdom). Browser APIs (Notification API, Page Visibility API, localStorage, HTMLAudioElement) мокируются через `vi.fn()` / `vi.spyOn()`.
- **Integration:** хуки (`useTimer`, `usePageVisibility`, `useNotifications`) и компоненты тестируются через `renderHook` / `render` с частичным мокированием браузерных API. localStorage заменяется in-memory реализацией.
- **E2E:** полные пользовательские сценарии через браузер (Playwright / browser-mode Vitest). Все browser API реальные; таймер ускоряется через fake timers (`vi.useFakeTimers`).
- **Изоляция данных:** каждый тест очищает localStorage через `localStorage.clear()` или сброс Zustand store в `beforeEach`.

## SVC-1: pomodoro-timer

### Acceptance-сценарии

| ID | Описание | Тип | Источник | Данные |
|----|----------|-----|----------|--------|
| TC-1 | `formatTime(1500)` возвращает строку `"25:00"`, `formatTime(65)` возвращает `"01:05"`, `formatTime(0)` возвращает `"00:00"` | unit | REQ-1, REQ-8, SVC-1 § 5 | fixture_format_time_cases |
| TC-2 | `validateDuration(25)` возвращает `true`; `validateDuration(1)` и `validateDuration(90)` возвращают `true` (граничные допустимые значения) | unit | REQ-13, SVC-1 § 4 | fixture_validation_valid |
| TC-3 | `validateDuration(0)`, `validateDuration(91)`, `validateDuration(-1)` и `validateDuration("abc")` возвращают `false` (граничные и невалидные значения) | unit | REQ-13, SVC-1 § 4 | fixture_validation_invalid |
| TC-4 | `phaseTransition('work', 0)` возвращает `{ phase: 'shortBreak', newCount: 1 }` — первое помодоро завершено, переход к короткому отдыху | unit | REQ-2, SVC-1 § 4 | — |
| TC-5 | `phaseTransition('work', 3)` возвращает `{ phase: 'longBreak', newCount: 4 }` — четвёртое помодоро завершено, переход к длинному перерыву | unit | REQ-2, REQ-10, SVC-1 § 4 | — |
| TC-6 | `phaseTransition('shortBreak', 2)` возвращает `{ phase: 'work', newCount: 2 }` — после короткого отдыха счётчик не меняется, переход к работе | unit | REQ-2, SVC-1 § 4 | — |
| TC-7 | `phaseTransition('longBreak', 4)` возвращает `{ phase: 'work', newCount: 0 }` — после длинного перерыва счётчик обнуляется (REQ-10) | unit | REQ-10, SVC-1 § 4 | — |
| TC-8 | Zustand store инициализируется с дефолтными значениями (`workDuration: 25`, `shortBreakDuration: 5`, `longBreakDuration: 15`, `autoStart: false`, `isRunning: false`, `currentPhase: 'work'`, `pomodoroCount: 0`) | unit | REQ-14, SVC-1 § 3 | fixture_default_state |
| TC-9 | Вызов экшена `startTimer()` устанавливает `isRunning: true` и записывает `startedAt` близким к `Date.now()` (допуск 100ms) | unit | REQ-1, SVC-1 § 4 | fixture_default_state |
| TC-10 | Вызов `pauseTimer()` при `isRunning: true` устанавливает `isRunning: false`, `startedAt: null`, значение `timeRemaining` фиксируется | unit | REQ-4, SVC-1 § 4 | fixture_running_state |
| TC-11 | Вызов `resumeTimer()` при `isRunning: false` и `timeRemaining: 300` устанавливает `isRunning: true`, `startedAt` близким к `Date.now()` | unit | REQ-4, SVC-1 § 4 | fixture_paused_state |
| TC-12 | Вызов `resetTimer()` восстанавливает `timeRemaining` до `currentPhase_duration * 60`, `isRunning` остаётся `false`, фаза и счётчик не меняются | unit | REQ-6, SVC-1 § 4 | fixture_running_state |
| TC-13 | Вызов `skipInterval()` при фазе `work` вызывает переход фазы и увеличивает `pomodoroCount`, `timeRemaining` становится длительностью следующей фазы | unit | REQ-9, SVC-1 § 4 | fixture_running_state |
| TC-14 | Вызов `skipInterval()` при фазе `shortBreak` переходит к `work`, `pomodoroCount` не меняется | unit | REQ-9, SVC-1 § 4 | fixture_break_state |
| TC-15 | Обновление `workDuration` до `45` через экшен настроек персистируется в Zustand store; `timeRemaining` текущего активного интервала не меняется | unit | REQ-5, SVC-1 § 4 | fixture_running_state |
| TC-16 | Установка `autoStart: true` через экшен настроек персистируется в store и применяется к последующим переходам | unit | REQ-7, SVC-1 § 4 | fixture_default_state |
| TC-17 | Вызов `resetSettings()` устанавливает `workDuration: 25`, `shortBreakDuration: 5`, `longBreakDuration: 15`, `autoStart: false` | unit | REQ-17, SVC-1 § 4 | fixture_custom_settings |
| TC-18 | Вычисление delta при восстановлении из localStorage: если `isRunning: true` и `startedAt` = `Date.now() - 120000`, то `timeRemaining` уменьшается на 120 секунд; если результат ≤ 0 — выполняется завершение интервала | unit | REQ-12, SVC-1 § 4 | fixture_persisted_running |
| TC-19 | Загрузка из localStorage с повреждёнными данными (строки вместо чисел, `null`, `undefined`, отсутствующие поля) — все невалидные поля заменяются дефолтными значениями | unit | REQ-14, SVC-1 § 4 | fixture_corrupted_storage |
| TC-20 | Загрузка из localStorage с `workDuration: 0` (ниже диапазона), `shortBreakDuration: 91` (выше диапазона) — оба поля заменяются дефолтами (25 и 5) | unit | REQ-13, REQ-14, SVC-1 § 4 | fixture_out_of_range_storage |
| TC-21 | Загрузка из пустого localStorage (первый запуск) — store инициализируется с дефолтными значениями без ошибок | unit | REQ-14, SVC-1 § 4 | fixture_empty_storage |
| TC-22 | localStorage недоступен (private browsing, SecurityError при доступе) — приложение инициализируется с дефолтами, работает без персистентности | unit | REQ-14, SVC-1 § 4 | fixture_storage_unavailable |
| TC-23 | Компонент `TimerDisplay` отображает время в формате `MM:SS`: при `timeRemaining: 1500` — `"25:00"`, при `timeRemaining: 65` — `"01:05"` | unit | REQ-1, SVC-1 § 5 | fixture_default_state |
| TC-24 | Компонент `TimerDisplay` отображает счётчик помодоро в формате `{pomodoroCount + 1}/4`: при `pomodoroCount: 0` — `"1/4"`, при `pomodoroCount: 3` — `"4/4"` | unit | REQ-10, SVC-1 § 5 | fixture_pomodoro_counter_states |
| TC-25 | Компонент `SettingsPanel` показывает сообщение об ошибке валидации при вводе `0` или `91` в поле длительности; поле не применяет значение в store | unit | REQ-13, SVC-1 § 5 | fixture_invalid_duration_inputs |
| TC-26 | Хук `useTimer` запускает `setInterval` при вызове `startTimer()` и обновляет `timeRemaining` каждую секунду через Date-based delta; после `pauseTimer()` интервал очищается | integration | REQ-1, REQ-4, SVC-1 § 4 | fixture_default_state |
| TC-27 | Хук `useTimer` при достижении `timeRemaining: 0` вызывает завершение интервала: воспроизводится звук (если `hasInteracted: true`), отображается notification (если permission granted), выполняется переход фазы | integration | REQ-2, REQ-3, SVC-1 § 4 | fixture_near_completion |
| TC-28 | Хук `usePageVisibility` при переходе вкладки в `hidden` и обратно в `visible` пересчитывает `timeRemaining` через delta `Date.now() - startedAt`; при `timeRemaining ≤ 0` — выполняется завершение интервала | integration | REQ-11, SVC-1 § 4 | fixture_visibility_change |
| TC-29 | Хук `useNotifications` при первом вызове `requestPermission()` вызывает `Notification.requestPermission()`; при permission `denied` — дальнейшие вызовы `sendNotification()` молча игнорируются | integration | REQ-15, SVC-1 § 4 | fixture_notification_states |
| TC-30 | При `hasInteracted: false` вызов `playSound()` не производит звук (HTMLAudioElement.play не вызывается); при `hasInteracted: true` — `play()` вызывается | integration | REQ-16, SVC-1 § 4 | fixture_audio_states |
| TC-31 | Пользователь нажимает "Старт", ждёт завершения рабочего интервала (fake timers), слышит сигнал, видит notification, таймер переходит к фазе `shortBreak` и отображает `5:00` | e2e | REQ-1, REQ-2, REQ-3 | fixture_e2e_default |
| TC-32 | Пользователь нажимает "Пауза", закрывает вкладку и открывает снова — таймер восстанавливает оставшееся время из localStorage, продолжение работает корректно | e2e | REQ-4, REQ-12 | fixture_e2e_default |
| TC-33 | Пользователь завершает 4 рабочих интервала — счётчик последовательно показывает `1/4`, `2/4`, `3/4`, `4/4`, затем запускается `longBreak` длительностью 15 мин, после его завершения счётчик сбрасывается до `1/4` | e2e | REQ-2, REQ-10 | fixture_e2e_default |
| TC-34 | Пользователь меняет `workDuration` на `45` в настройках — текущий активный интервал не меняется, следующий рабочий интервал стартует с `45:00`; настройка восстанавливается после перезагрузки | e2e | REQ-5, REQ-7, REQ-12 | fixture_e2e_custom_settings |
| TC-35 | `document.title` обновляется в реальном времени при работающем таймере: при `timeRemaining: 1499` — `"24:59 — Pomodoro"`; при паузе или до старта — стандартный заголовок | e2e | REQ-8 | fixture_e2e_default |

### Тестовые данные

| Fixture | Описание | Поля |
|---------|----------|------|
| fixture_format_time_cases | Входные секунды и ожидаемые строки для `formatTime` | cases: [{input: 1500, expected: "25:00"}, {input: 65, expected: "01:05"}, {input: 0, expected: "00:00"}, {input: 5400, expected: "90:00"}] |
| fixture_validation_valid | Допустимые значения длительности (граничные и типичные) | values: [1, 25, 45, 90] |
| fixture_validation_invalid | Недопустимые значения длительности | values: [0, 91, -1, "abc", null, 1.5] |
| fixture_default_state | Zustand store с дефолтными значениями | workDuration: 25, shortBreakDuration: 5, longBreakDuration: 15, autoStart: false, currentPhase: "work", pomodoroCount: 0, timeRemaining: 1500, isRunning: false, startedAt: null, hasInteracted: false |
| fixture_running_state | Zustand store с запущенным рабочим интервалом | workDuration: 25, shortBreakDuration: 5, longBreakDuration: 15, autoStart: false, currentPhase: "work", pomodoroCount: 1, timeRemaining: 900, isRunning: true, startedAt: (Date.now()-600000), hasInteracted: true |
| fixture_paused_state | Zustand store с таймером на паузе | workDuration: 25, shortBreakDuration: 5, longBreakDuration: 15, autoStart: false, currentPhase: "work", pomodoroCount: 0, timeRemaining: 300, isRunning: false, startedAt: null, hasInteracted: true |
| fixture_break_state | Zustand store в фазе короткого перерыва | workDuration: 25, shortBreakDuration: 5, longBreakDuration: 15, autoStart: false, currentPhase: "shortBreak", pomodoroCount: 2, timeRemaining: 180, isRunning: true, startedAt: (Date.now()-120000), hasInteracted: true |
| fixture_custom_settings | Store с изменёнными пользователем настройками | workDuration: 45, shortBreakDuration: 10, longBreakDuration: 20, autoStart: true, currentPhase: "work", pomodoroCount: 0, timeRemaining: 2700, isRunning: false, startedAt: null, hasInteracted: false |
| fixture_persisted_running | Данные localStorage для восстановления работающего таймера (прошло 120 сек) | key: "pomodoro-timer-store", workDuration: 25, currentPhase: "work", pomodoroCount: 1, timeRemaining: 1500, isRunning: true, startedAt: (Date.now()-120000), hasInteracted: true |
| fixture_corrupted_storage | Повреждённые данные в localStorage | key: "pomodoro-timer-store", workDuration: "twenty-five", shortBreakDuration: null, longBreakDuration: undefined, autoStart: "yes", currentPhase: "unknown", pomodoroCount: -5, timeRemaining: "hello", isRunning: 1 |
| fixture_out_of_range_storage | Данные в localStorage с числами вне диапазона [1, 90] | key: "pomodoro-timer-store", workDuration: 0, shortBreakDuration: 91, longBreakDuration: -1, currentPhase: "work", pomodoroCount: 0, isRunning: false |
| fixture_empty_storage | Пустой localStorage (первый запуск приложения) | localStorage: {} |
| fixture_storage_unavailable | localStorage недоступен — имитация SecurityError | localStorage.getItem/setItem throws SecurityError("localStorage is not available for this origin") |
| fixture_near_completion | Store с таймером, у которого осталась 1 секунда | workDuration: 25, currentPhase: "work", pomodoroCount: 0, timeRemaining: 1, isRunning: true, startedAt: (Date.now()-1499000), hasInteracted: true |
| fixture_visibility_change | Store в момент срабатывания visibilitychange (таймер работает 15 мин) | currentPhase: "work", timeRemaining: 600, isRunning: true, startedAt: (Date.now()-900000), hasInteracted: true |
| fixture_notification_states | Состояния разрешения Notification API | states: [{permission: "granted", shouldSend: true}, {permission: "denied", shouldSend: false}, {permission: "default", shouldSend: false}] |
| fixture_audio_states | Состояния флага hasInteracted и ожидаемое поведение audio | cases: [{hasInteracted: false, playCalled: false}, {hasInteracted: true, playCalled: true}] |
| fixture_pomodoro_counter_states | Значения pomodoroCount для проверки отображения счётчика | cases: [{pomodoroCount: 0, display: "1/4"}, {pomodoroCount: 1, display: "2/4"}, {pomodoroCount: 2, display: "3/4"}, {pomodoroCount: 3, display: "4/4"}] |
| fixture_invalid_duration_inputs | Невалидные и граничные вводы в поле длительности | inputs: [{value: "0", expectError: true}, {value: "91", expectError: true}, {value: "-5", expectError: true}, {value: "25", expectError: false}, {value: "1", expectError: false}, {value: "90", expectError: false}] |
| fixture_e2e_default | Начальное состояние браузера для e2e-тестов | localStorage: {}, fakeTimers: true, notificationPermission: "granted", audioAutoplay: true |
| fixture_e2e_custom_settings | Начальное состояние с пользовательскими настройками для e2e | localStorage: {"pomodoro-timer-store": "{workDuration:45,shortBreakDuration:10,longBreakDuration:20,autoStart:false}"}, fakeTimers: true |

## Системные тест-сценарии

*Системных тест-сценариев нет.* Приложение standalone — нет межсервисных взаимодействий, нет STS-N в Design. E2E-тесты полного пользовательского цикла описаны в per-service секции SVC-1 (TC-31..TC-35).

## Матрица покрытия

| Источник | TC |
|----------|----|
| REQ-1 | TC-9, TC-23, TC-26, TC-31, TC-35 |
| REQ-2 | TC-4, TC-5, TC-6, TC-27, TC-31, TC-33 |
| REQ-3 | TC-27, TC-31 |
| REQ-4 | TC-10, TC-11, TC-26, TC-32 |
| REQ-5 | TC-15, TC-34 |
| REQ-6 | TC-12 |
| REQ-7 | TC-16, TC-34 |
| REQ-8 | TC-35 |
| REQ-9 | TC-13, TC-14 |
| REQ-10 | TC-7, TC-24, TC-33 |
| REQ-11 | TC-28 |
| REQ-12 | TC-18, TC-32, TC-34 |
| REQ-13 | TC-2, TC-3, TC-20, TC-25 |
| REQ-14 | TC-8, TC-19, TC-20, TC-21, TC-22 |
| REQ-15 | TC-29 |
| REQ-16 | TC-30 |
| REQ-17 | TC-17 |

## Блоки тестирования

| BLOCK | TC | Сервисы | Dev BLOCK |
|-------|----|---------|-----------|
| BLOCK-1 | TC-1..TC-3 | pomodoro-timer (utils: formatTime, validateDuration) | BLOCK-4 |
| BLOCK-2 | TC-4..TC-7 | pomodoro-timer (utils: phaseTransition) | BLOCK-5 |
| BLOCK-3 | TC-8..TC-22 | pomodoro-timer (store: timerStore, logic, localStorage) | BLOCK-6 |
| BLOCK-4 | TC-23..TC-24 | pomodoro-timer (component: TimerDisplay) | BLOCK-10 |
| BLOCK-5 | TC-25 | pomodoro-timer (component: SettingsPanel) | BLOCK-12 |
| BLOCK-6 | TC-26..TC-27 | pomodoro-timer (hook: useTimer) | BLOCK-7 |
| BLOCK-7 | TC-28 | pomodoro-timer (hook: usePageVisibility) | BLOCK-8 |
| BLOCK-8 | TC-29..TC-30 | pomodoro-timer (hook: useNotifications) | BLOCK-9 |
| BLOCK-9 | TC-31 | pomodoro-timer (e2e: полный рабочий интервал) | BLOCK-14 |
| BLOCK-10 | TC-32 | pomodoro-timer (e2e: пауза + восстановление) | BLOCK-15 |
| BLOCK-11 | TC-33 | pomodoro-timer (e2e: 4 помодоро + longBreak) | BLOCK-16 |
| BLOCK-12 | TC-34 | pomodoro-timer (e2e: настройки persist) | BLOCK-17 |
| BLOCK-13 | TC-35 | pomodoro-timer (e2e: document.title) | BLOCK-18 |

## Предложения

_Все предложения обработаны._

## Отвергнутые предложения

_Отвергнутых предложений нет._
