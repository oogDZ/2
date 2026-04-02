---
description: Помодоро таймер — простое standalone веб-приложение для личного управления временем по технике Pomodoro. Таймер с настраиваемыми интервалами работы и отдыха, звуковые и визуальные уведомления. Без бэкенда, данные в localStorage. — проектирование распределения ответственностей между сервисами. — план тестов. — план разработки.
standard: specs/.instructions/analysis/plan-dev/standard-plan-dev.md
standard-version: v1.3
index: specs/analysis/README.md
parent: plan-test.md
status: RUNNING
milestone: v0.1.0
---

# 0002: Pomodoro timer — Plan Dev

## Резюме

Реализация pomodoro-timer затрагивает 1 сервис: `pomodoro-timer` (standalone SPA). Всего 18 задач (3 INFRA + 15 per-service). Средняя сложность: 3.8/10. Кросс-сервисных зависимостей нет. Порядок выполнения: INFRA (TASK-1..3) → утилиты (TASK-5..6) → store (TASK-7) → хуки (TASK-8..10) → UI-компоненты (TASK-11..13) → сборка App (TASK-14) → e2e-тесты (TASK-15..19). Блоков выполнения: 17, волн: 8 (wave 0..7).

## SVC-1: pomodoro-timer

### Задачи

#### TASK-1: Vite-проект scaffold
- **Сложность:** 3/10
- **Приоритет:** high
- **Зависимости:** —
- **TC:** INFRA
- **Источник:** SVC-1 § 5
- **Issue:** [#1](https://github.com/oogDZ/2/issues/1)
- **Type:** infra

Подзадачи:
- [ ] 1.1. Создать `package.json` с зависимостями: react 18, react-dom 18, typescript 5, vite 5, zustand 4, @vitejs/plugin-react; devDependencies: vitest 1, @vitest/ui, @testing-library/react, @testing-library/user-event, jsdom, @types/react, @types/react-dom
- [ ] 1.2. Создать `vite.config.ts`: `@vitejs/plugin-react`, alias `@` → `src/pomodoro-timer`, resolve extensions, инлайн vitest-конфигурация (environment: jsdom, globals: true, setupFiles) (deps: 1.1)
- [ ] 1.3. Создать `tsconfig.json`: `strict: true`, `target: ES2022`, `moduleResolution: bundler`, пути alias `@/*`, `jsx: react-jsx` (deps: 1.1)
- [ ] 1.4. Создать `index.html`: точка входа Vite, `<div id="root">`, скрипт `src/pomodoro-timer/app/main.tsx`
- [ ] 1.5. Создать `src/pomodoro-timer/app/main.tsx`: `ReactDOM.createRoot(document.getElementById('root')!).render(<App />)`, импорт `globals.css`
- [ ] 1.6. Создать `src/pomodoro-timer/app/App.tsx`: скелетный корневой компонент (пустая разметка, заготовка под Timer + Settings layout)
- [ ] 1.7. Создать `src/pomodoro-timer/styles/globals.css`: `@tailwind base`, `@tailwind components`, `@tailwind utilities`, CSS-переменные цветов (deps: 1.1)

---

#### TASK-2: Tailwind CSS 4 конфигурация
- **Сложность:** 3/10
- **Приоритет:** high
- **Зависимости:** TASK-1
- **TC:** INFRA
- **Источник:** SVC-1 § 5, SVC-1 § 9
- **Issue:** [#2](https://github.com/oogDZ/2/issues/2)
- **Type:** infra

Подзадачи:
- [ ] 2.1. Создать `postcss.config.js`: подключить `tailwindcss` и `autoprefixer`
- [ ] 2.2. Создать `tailwind.config.ts`: семантическая палитра токенов `primary`, `surface`, `muted`, `destructive` (не дефолтные цвета Tailwind); z-index шкала; тени; content-пути `src/pomodoro-timer/**/*.{ts,tsx}` (deps: 2.1)
- [ ] 2.3. Обновить `src/pomodoro-timer/styles/globals.css`: добавить CSS-переменные семантической палитры (`--color-primary`, `--color-surface`, `--color-muted`, `--color-destructive`) и связать с Tailwind-токенами через `@layer base` (deps: 2.2)

---

#### TASK-3: TypeScript-типы, аудио-ассет и Vitest setup
- **Сложность:** 3/10
- **Приоритет:** high
- **Зависимости:** TASK-1
- **TC:** INFRA
- **Источник:** SVC-1 § 3, SVC-1 § 5, SVC-1 § 7
- **Issue:** [#3](https://github.com/oogDZ/2/issues/3)
- **Type:** infra

Подзадачи:
- [ ] 3.1. Создать `src/pomodoro-timer/types/timer.ts`: экспортировать `TimerPhase = 'work' | 'shortBreak' | 'longBreak'`, `TimerState` (все поля store из Design § 3), `TimerActions` (интерфейс экшенов store: `startTimer`, `pauseTimer`, `resumeTimer`, `resetTimer`, `skipInterval`, `updateSettings`, `resetSettings`)
- [ ] 3.2. Добавить `src/pomodoro-timer/assets/notification.mp3`: поместить звуковой файл сигнала завершения интервала (бинарный ассет для Vite)
- [ ] 3.3. Создать `src/pomodoro-timer/tests/setup.ts`: глобальный setup для Vitest — мок `localStorage` (in-memory реализация с `getItem`/`setItem`/`removeItem`/`clear`), мок `Notification` API (`vi.fn()` для `requestPermission`, `Notification.permission`), мок `HTMLAudioElement.play` (`vi.fn().mockResolvedValue(undefined)`), `beforeEach(() => localStorage.clear())`
- [ ] 3.4. Прописать `setupFiles: ['./src/pomodoro-timer/tests/setup.ts']` в vitest-конфигурации внутри `vite.config.ts` и убедиться что `environment: 'jsdom'`, `globals: true` (deps: 3.3)

---

#### TASK-5: Утилиты formatTime и validateDuration
- **Сложность:** 2/10
- **Приоритет:** high
- **Зависимости:** TASK-3
- **TC:** TC-1, TC-2, TC-3
- **Источник:** SVC-1 § 4, SVC-1 § 5
- **Issue:** [#4](https://github.com/oogDZ/2/issues/4)
- **Type:** feature

Подзадачи:
- [ ] 5.1. Создать `src/pomodoro-timer/utils/formatTime.ts`: функция `formatTime(seconds: number): string`, форматирует секунды в строку `"MM:SS"` (отрицательные значения → `"00:00"`). Покрыть граничные случаи: 0, 65, 1500, 5400
- [ ] 5.2. Создать `src/pomodoro-timer/utils/validateDuration.ts`: функция `validateDuration(value: unknown): boolean`, возвращает `true` если значение является целым числом в диапазоне [1, 90]; `false` для 0, 91, -1, строк, `null`, `undefined`, дробных чисел
- [ ] 5.3. Создать `src/pomodoro-timer/utils/formatTime.test.ts`: unit-тесты для `formatTime` с fixture_format_time_cases (TC-1)
- [ ] 5.4. Создать `src/pomodoro-timer/utils/validateDuration.test.ts`: unit-тесты для `validateDuration` с fixture_validation_valid (TC-2) и fixture_validation_invalid (TC-3)

---

#### TASK-6: Утилита phaseTransition
- **Сложность:** 3/10
- **Приоритет:** high
- **Зависимости:** TASK-3
- **TC:** TC-4, TC-5, TC-6, TC-7
- **Источник:** SVC-1 § 4, SVC-1 § 7, SVC-1 § 9
- **Issue:** [#5](https://github.com/oogDZ/2/issues/5)
- **Type:** feature

Подзадачи:
- [ ] 6.1. Создать `src/pomodoro-timer/utils/phaseTransition.ts`: чистая функция `phaseTransition(currentPhase: TimerPhase, pomodoroCount: number): { phase: TimerPhase; newCount: number }`. Логика: `work` + count < 3 → `{ shortBreak, count + 1 }`; `work` + count === 3 → `{ longBreak, count + 1 }`; `shortBreak` → `{ work, count }`; `longBreak` → `{ work, 0 }`. Нет зависимостей от React/Zustand (SVC-1 § 9)
- [ ] 6.2. Создать `src/pomodoro-timer/utils/phaseTransition.test.ts`: unit-тесты для всех 4 переходов — TC-4 (`work`, 0 → `shortBreak`, 1), TC-5 (`work`, 3 → `longBreak`, 4), TC-6 (`shortBreak`, 2 → `work`, 2), TC-7 (`longBreak`, 4 → `work`, 0)

---

#### TASK-7: Zustand store (timerStore) с persist middleware
- **Сложность:** 6/10
- **Приоритет:** high
- **Зависимости:** TASK-3, TASK-5, TASK-6
- **TC:** TC-8, TC-9, TC-10, TC-11, TC-12, TC-13, TC-14, TC-15, TC-16, TC-17, TC-18, TC-19, TC-20, TC-21, TC-22
- **Источник:** SVC-1 § 3, SVC-1 § 4, SVC-1 § 7, SVC-1 § 9
- **Issue:** [#6](https://github.com/oogDZ/2/issues/6)
- **Type:** feature

Подзадачи:
- [ ] 7.1. Создать `src/pomodoro-timer/store/timerStore.ts`: Zustand store с `persist` middleware и ключом `"pomodoro-timer-store"`. Полный state: `workDuration`, `shortBreakDuration`, `longBreakDuration`, `autoStart`, `currentPhase`, `pomodoroCount`, `timeRemaining`, `isRunning`, `startedAt`, `hasInteracted` — все дефолты по Design § 3
- [ ] 7.2. Реализовать экшены `startTimer()`, `pauseTimer()`, `resumeTimer()`, `resetTimer()`, `skipInterval()`: логика по Design § 4, `skipInterval` использует `phaseTransition` из TASK-6, счётчик увеличивается только при пропуске `work`-фазы (deps: 7.1)
- [ ] 7.3. Реализовать экшены настроек: `updateSettings(partial: Partial<TimerSettings>)` (применяет к store без изменения текущего `timeRemaining`) и `resetSettings()` (workDuration: 25, shortBreakDuration: 5, longBreakDuration: 15, autoStart: false) (deps: 7.1)
- [ ] 7.4. Реализовать fallback-валидацию при десериализации из localStorage: persist `onRehydrateStorage` проверяет каждое числовое поле через `validateDuration`, невалидные поля заменяются дефолтами (REQ-14). Обработать `SecurityError` при недоступности localStorage (deps: 7.1, 7.2)
- [ ] 7.5. Реализовать логику восстановления состояния при перезагрузке (REQ-12): если `isRunning: true` и `startedAt ≠ null` — при `onRehydrateStorage` вычислить `elapsed = Math.floor((Date.now() - startedAt) / 1000)`, скорректировать `timeRemaining`; если `≤ 0` — выполнить переход фазы через `phaseTransition` (deps: 7.1, 7.4)
- [ ] 7.6. Создать `src/pomodoro-timer/store/timerStore.test.ts`: unit-тесты TC-8..TC-22 с соответствующими fixture_* (fixture_default_state, fixture_running_state, fixture_paused_state, fixture_break_state, fixture_custom_settings, fixture_persisted_running, fixture_corrupted_storage, fixture_out_of_range_storage, fixture_empty_storage, fixture_storage_unavailable) (deps: 7.1..7.5)

---

#### TASK-8: Хук useTimer (setInterval, Date-based delta, завершение интервала)
- **Сложность:** 6/10
- **Приоритет:** high
- **Зависимости:** TASK-7
- **TC:** TC-26, TC-27
- **Источник:** SVC-1 § 4, SVC-1 § 9
- **Issue:** [#7](https://github.com/oogDZ/2/issues/7)
- **Type:** feature

Подзадачи:
- [ ] 8.1. Создать `src/pomodoro-timer/hooks/useTimer.ts`: хук управляет `setInterval(1000)` при `isRunning: true`. При каждом тике вычисляет `timeRemaining = Math.ceil((endTime - Date.now()) / 1000)` (Date-based delta, `endTime = Date.now() + timeRemaining * 1000` вычисляется при старте). Cleanup интервала при паузе или unmount
- [ ] 8.2. Реализовать обработку завершения интервала в `useTimer`: при `timeRemaining ≤ 0` — вызвать `playSound()` (если `hasInteracted`), отправить notification (если permission granted), выполнить переход фазы через `phaseTransition`, если `autoStart` — сразу запустить следующий интервал; иначе `isRunning = false` (deps: 8.1)
- [ ] 8.3. Реализовать обновление `document.title` в `useTimer`: при каждом тике обновлять `document.title = "${formatTime(timeRemaining)} — Pomodoro"` при `isRunning: true`; при паузе/до старта восстанавливать стандартный заголовок `"Pomodoro"` (deps: 8.1)
- [ ] 8.4. Создать `src/pomodoro-timer/hooks/useTimer.test.ts`: integration-тесты TC-26 (setInterval запускается/очищается при старт/пауза через `vi.useFakeTimers`) и TC-27 (завершение интервала: звук + notification + переход фазы при `timeRemaining → 0`) с fixture_default_state и fixture_near_completion (deps: 8.1..8.3)

---

#### TASK-9: Хук usePageVisibility (Page Visibility API)
- **Сложность:** 4/10
- **Приоритет:** high
- **Зависимости:** TASK-7
- **TC:** TC-28
- **Источник:** SVC-1 § 4
- **Issue:** [#8](https://github.com/oogDZ/2/issues/8)
- **Type:** feature

Подзадачи:
- [ ] 9.1. Создать `src/pomodoro-timer/hooks/usePageVisibility.ts`: хук подписывается на `visibilitychange`. При `document.visibilityState === 'visible'` и `isRunning: true` — пересчитать `timeRemaining = Math.ceil((endTime - Date.now()) / 1000)` через delta `Date.now() - startedAt`; если `timeRemaining ≤ 0` — вызвать завершение интервала (аналогично `useTimer`). Cleanup `removeEventListener` при unmount
- [ ] 9.2. Создать `src/pomodoro-timer/hooks/usePageVisibility.test.ts`: integration-тест TC-28 — симуляция `visibilitychange` hidden → visible через `document.dispatchEvent(new Event('visibilitychange'))` + `vi.useFakeTimers`, проверка пересчёта `timeRemaining` и вызова завершения при `timeRemaining ≤ 0` с fixture_visibility_change (deps: 9.1)

---

#### TASK-10: Хук useNotifications и воспроизведение звука
- **Сложность:** 4/10
- **Приоритет:** high
- **Зависимости:** TASK-3, TASK-7
- **TC:** TC-29, TC-30
- **Источник:** SVC-1 § 4, SVC-1 § 5, SVC-1 § 9
- **Issue:** [#9](https://github.com/oogDZ/2/issues/9)
- **Type:** feature

Подзадачи:
- [ ] 10.1. Создать `src/pomodoro-timer/hooks/useNotifications.ts`: хук инкапсулирует `Notification.requestPermission()` (вызывается при первом `startTimer`, устанавливает `hasInteracted = true`) и `sendNotification(title, body)` (молча игнорирует если permission !== `"granted"`)
- [ ] 10.2. Реализовать `playSound()` в `useNotifications` (или отдельный util): создаёт `new Audio(notificationMp3)` и вызывает `.play()` — **только если `hasInteracted: true`** (REQ-16). При `hasInteracted: false` — пропустить без ошибки (deps: 10.1)
- [ ] 10.3. Создать `src/pomodoro-timer/hooks/useNotifications.test.ts`: integration-тесты TC-29 (requestPermission вызывается при первом startTimer; при permission `denied` sendNotification не отправляет) и TC-30 (playSound не вызывает `HTMLAudioElement.play` при `hasInteracted: false`; вызывает при `hasInteracted: true`) с fixture_notification_states и fixture_audio_states (deps: 10.1, 10.2)

---

#### TASK-11: Компонент TimerDisplay
- **Сложность:** 3/10
- **Приоритет:** high
- **Зависимости:** TASK-5, TASK-7
- **TC:** TC-23, TC-24
- **Источник:** SVC-1 § 5
- **Issue:** [#10](https://github.com/oogDZ/2/issues/10)
- **Type:** feature

Подзадачи:
- [ ] 11.1. Создать `src/pomodoro-timer/components/timer-display/TimerDisplay.tsx`: компонент читает `timeRemaining`, `currentPhase`, `pomodoroCount` из Zustand store. Отображает время через `formatTime(timeRemaining)` в формате `MM:SS`, название текущей фазы (work → `"Работа"`, shortBreak → `"Короткий перерыв"`, longBreak → `"Длинный перерыв"`), счётчик серии `${pomodoroCount + 1}/4`. Семантические Tailwind-классы (токены `primary`, `surface`, `muted`)
- [ ] 11.2. Создать `src/pomodoro-timer/components/timer-display/TimerDisplay.test.tsx`: unit-тесты TC-23 (отображает `"25:00"` при `timeRemaining: 1500` и `"01:05"` при `timeRemaining: 65`) и TC-24 (счётчик `"1/4"` при `pomodoroCount: 0`, `"4/4"` при `pomodoroCount: 3`) с fixture_default_state и fixture_pomodoro_counter_states через `render` + `screen.getByText` (deps: 11.1)

---

#### TASK-12: Компонент TimerControls
- **Сложность:** 3/10
- **Приоритет:** high
- **Зависимости:** TASK-7, TASK-8
- **TC:** TC-31
- **Источник:** SVC-1 § 5
- **Issue:** [#11](https://github.com/oogDZ/2/issues/11)
- **Type:** feature

Подзадачи:
- [ ] 12.1. Создать `src/pomodoro-timer/components/timer-controls/TimerControls.tsx`: компонент читает `isRunning` из store, рендерит кнопки "Старт"/"Пауза" (переключаются по `isRunning`), "Сброс", "Пропуск". Кнопки вызывают соответствующие экшены store (`startTimer`/`pauseTimer`, `resetTimer`, `skipInterval`). Семантические Tailwind-классы
- [ ] 12.2. Убедиться, что при первом нажатии "Старт" хук `useNotifications` вызывает `requestPermission()` и устанавливает `hasInteracted = true` (интеграция TimerControls + useTimer + useNotifications) (deps: 12.1, TASK-10)

---

#### TASK-13: Компонент SettingsPanel
- **Сложность:** 4/10
- **Приоритет:** medium
- **Зависимости:** TASK-5, TASK-7
- **TC:** TC-25
- **Источник:** SVC-1 § 4, SVC-1 § 5
- **Issue:** [#12](https://github.com/oogDZ/2/issues/12)
- **Type:** feature

Подзадачи:
- [ ] 13.1. Создать `src/pomodoro-timer/components/settings-panel/SettingsPanel.tsx`: компонент читает `workDuration`, `shortBreakDuration`, `longBreakDuration`, `autoStart` из store. Три числовых input + тумблер автостарта + кнопка "Сбросить настройки". При вводе значения — валидация через `validateDuration`; при ошибке — inline-сообщение об ошибке, значение в store не применяется (REQ-13). При валидном вводе — вызов `updateSettings`
- [ ] 13.2. Создать `src/pomodoro-timer/components/settings-panel/SettingsPanel.test.tsx`: unit-тест TC-25 — ввод невалидного значения `"0"` и `"91"` в input длительности → сообщение об ошибке visible, store не обновлён; ввод `"25"` → ошибки нет, store обновлён. Использовать `@testing-library/user-event` и fixture_invalid_duration_inputs (deps: 13.1)

---

#### TASK-14: App.tsx — сборка компонентов + document.title
- **Сложность:** 3/10
- **Приоритет:** high
- **Зависимости:** TASK-8, TASK-9, TASK-10, TASK-11, TASK-12, TASK-13
- **TC:** TC-35
- **Источник:** SVC-1 § 4, SVC-1 § 5
- **Issue:** [#13](https://github.com/oogDZ/2/issues/13)
- **Type:** feature

Подзадачи:
- [ ] 14.1. Обновить `src/pomodoro-timer/app/App.tsx`: смонтировать `TimerDisplay`, `TimerControls`, `SettingsPanel` в layout. Подключить хуки `useTimer()`, `usePageVisibility()`, `useNotifications()` — вызываются на уровне `App` или отдельного wrapper-хука `usePomodoro`
- [ ] 14.2. Убедиться, что обновление `document.title` в `useTimer` (8.3) работает в контексте полного приложения: при `isRunning: true` title обновляется каждую секунду; при паузе/до старта — `"Pomodoro"` (deps: 14.1, TASK-8)

---

#### TASK-15: E2E-тест TC-31 — полный рабочий интервал → переход к shortBreak
- **Сложность:** 5/10
- **Приоритет:** high
- **Зависимости:** TASK-14
- **TC:** TC-31
- **Источник:** SVC-1 § 4
- **Issue:** [#14](https://github.com/oogDZ/2/issues/14)
- **Type:** test

Подзадачи:
- [ ] 15.1. Создать `src/pomodoro-timer/tests/e2e/TC-31.test.tsx`: рендер полного приложения с `vi.useFakeTimers()` и fixture_e2e_default. Нажать "Старт" через `userEvent.click`, продвинуть fake timers на 25 × 60 секунд, проверить: `HTMLAudioElement.play` вызван (мок из setup.ts), `Notification` создана, таймер отображает `"05:00"`, текущая фаза — `shortBreak`
- [ ] 15.2. Проверить дополнительные условия TC-31: `document.title` содержал `"— Pomodoro"` в процессе отсчёта; после перехода к shortBreak `document.title` обновился (deps: 15.1)

---

#### TASK-16: E2E-тест TC-32 — пауза → перезагрузка → восстановление состояния
- **Сложность:** 5/10
- **Приоритет:** high
- **Зависимости:** TASK-14
- **TC:** TC-32
- **Источник:** SVC-1 § 4
- **Issue:** [#15](https://github.com/oogDZ/2/issues/15)
- **Type:** test

Подзадачи:
- [ ] 16.1. Создать `src/pomodoro-timer/tests/e2e/TC-32.test.tsx`: рендер приложения, нажать "Старт", продвинуть fake timers на 5 минут, нажать "Пауза". Сохранить текущий `timeRemaining` из store. Симулировать перезагрузку: `localStorage` сохраняет состояние (через Zustand persist), размонтировать + смонтировать App заново. Проверить: `timeRemaining` восстановлен из localStorage (± 1 сек), `isRunning` = `false` (была пауза), фаза и `pomodoroCount` не изменились
- [ ] 16.2. Проверить продолжение работы после восстановления: нажать "Продолжить", продвинуть fake timers до нуля — переход к следующей фазе выполняется корректно (deps: 16.1)

---

#### TASK-17: E2E-тест TC-33 — 4 помодоро → longBreak → сброс счётчика
- **Сложность:** 5/10
- **Приоритет:** high
- **Зависимости:** TASK-14
- **TC:** TC-33
- **Источник:** SVC-1 § 4
- **Issue:** [#16](https://github.com/oogDZ/2/issues/16)
- **Type:** test

Подзадачи:
- [ ] 17.1. Создать `src/pomodoro-timer/tests/e2e/TC-33.test.tsx`: fixture_e2e_default + `autoStart: true` (для непрерывного прогона). Нажать "Старт", продвинуть fake timers сквозь 4 рабочих интервала + 3 коротких перерыва. Проверять счётчик после каждого завершённого помодоро: `"1/4"` → `"2/4"` → `"3/4"` → `"4/4"`. После 4-го помодоро — таймер переходит в `longBreak` (15:00). После завершения `longBreak` — счётчик сбрасывается до `"1/4"`
- [ ] 17.2. Проверить что после `longBreak` следующий запуск начинает новую серию с `pomodoroCount = 0` (отображается `"1/4"`) (deps: 17.1)

---

#### TASK-18: E2E-тест TC-34 — настройки persist и применение к следующему интервалу
- **Сложность:** 5/10
- **Приоритет:** medium
- **Зависимости:** TASK-14
- **TC:** TC-34
- **Источник:** SVC-1 § 4, SVC-1 § 5
- **Issue:** [#17](https://github.com/oogDZ/2/issues/17)
- **Type:** test

Подзадачи:
- [ ] 18.1. Создать `src/pomodoro-timer/tests/e2e/TC-34.test.tsx`: рендер приложения, нажать "Старт" (запустить текущий рабочий интервал 25 мин). Изменить `workDuration` на `45` через SettingsPanel input + submit. Проверить: `timeRemaining` активного интервала НЕ изменился (остаётся ≤ 1500), store.`workDuration` = 45. Завершить текущий интервал (fake timers), перейти к shortBreak, завершить shortBreak — следующий рабочий интервал стартует с `2700` (45 × 60)
- [ ] 18.2. Симулировать перезагрузку после изменения настроек: размонтировать + смонтировать App, проверить что `workDuration` = 45 восстановлен из localStorage (fixture_e2e_custom_settings) (deps: 18.1)

---

#### TASK-19: E2E-тест TC-35 — document.title обновляется в реальном времени
- **Сложность:** 3/10
- **Приоритет:** medium
- **Зависимости:** TASK-14
- **TC:** TC-35
- **Источник:** SVC-1 § 4
- **Issue:** [#18](https://github.com/oogDZ/2/issues/18)
- **Type:** test

Подзадачи:
- [ ] 19.1. Создать `src/pomodoro-timer/tests/e2e/TC-35.test.tsx`: рендер приложения с fixture_e2e_default + `vi.useFakeTimers()`. До нажатия "Старт" — `document.title` = `"Pomodoro"` (стандартный). Нажать "Старт", продвинуть на 1 секунду — `document.title` = `"24:59 — Pomodoro"`. Нажать "Пауза" — `document.title` возвращается к `"Pomodoro"`
- [ ] 19.2. Проверить граничный случай: при `timeRemaining: 1` → `document.title` = `"00:01 — Pomodoro"` (deps: 19.1)

---

## Кросс-сервисные зависимости

*Кросс-сервисных зависимостей нет.*

## Маппинг GitHub Issues

| Элемент | Маппинг |
|---------|---------|
| TASK-N | → Issue title |
| Подзадачи | → Чек-лист в Issue body |
| Приоритет | → Label `priority/{value}` |
| Зависимости | → "Blocked by #N" в Issue body |
| TC | → Ссылка на TC-N в Issue body |
| Milestone | → Milestone из frontmatter Discussion |

## Блоки выполнения

| BLOCK | Задачи | Сервисы | Зависимости | Wave |
|-------|--------|---------|-------------|------|
| BLOCK-1 | TASK-1 | pomodoro-timer (INFRA: scaffold) | — | 0 |
| BLOCK-2 | TASK-2 | pomodoro-timer (INFRA: tailwind) | BLOCK-1 | 1 |
| BLOCK-3 | TASK-3 | pomodoro-timer (INFRA: types + audio + vitest setup) | BLOCK-1 | 1 |
| BLOCK-4 | TASK-5 | pomodoro-timer (utils: formatTime, validateDuration) | BLOCK-3 | 2 |
| BLOCK-5 | TASK-6 | pomodoro-timer (utils: phaseTransition) | BLOCK-3 | 2 |
| BLOCK-6 | TASK-7 | pomodoro-timer (store: timerStore + persist) | BLOCK-4, BLOCK-5 | 3 |
| BLOCK-7 | TASK-8 | pomodoro-timer (hook: useTimer) | BLOCK-6 | 4 |
| BLOCK-8 | TASK-9 | pomodoro-timer (hook: usePageVisibility) | BLOCK-6 | 4 |
| BLOCK-9 | TASK-10 | pomodoro-timer (hook: useNotifications + audio) | BLOCK-3, BLOCK-6 | 4 |
| BLOCK-10 | TASK-11 | pomodoro-timer (component: TimerDisplay) | BLOCK-4, BLOCK-6 | 5 |
| BLOCK-11 | TASK-12 | pomodoro-timer (component: TimerControls) | BLOCK-6, BLOCK-7 | 5 |
| BLOCK-12 | TASK-13 | pomodoro-timer (component: SettingsPanel) | BLOCK-4, BLOCK-6 | 5 |
| BLOCK-13 | TASK-14 | pomodoro-timer (App.tsx: composition + document.title) | BLOCK-7, BLOCK-8, BLOCK-9, BLOCK-10, BLOCK-11, BLOCK-12 | 6 |
| BLOCK-14 | TASK-15 | pomodoro-timer (e2e: TC-31 — полный рабочий интервал → shortBreak) | BLOCK-13 | 7 |
| BLOCK-15 | TASK-16 | pomodoro-timer (e2e: TC-32 — пауза → перезагрузка → восстановление) | BLOCK-13 | 7 |
| BLOCK-16 | TASK-17 | pomodoro-timer (e2e: TC-33 — 4 помодоро → longBreak → сброс счётчика) | BLOCK-13 | 7 |
| BLOCK-17 | TASK-18 | pomodoro-timer (e2e: TC-34 — настройки persist и применение к следующему интервалу) | BLOCK-13 | 7 |
| BLOCK-18 | TASK-19 | pomodoro-timer (e2e: TC-35 — document.title обновляется в реальном времени) | BLOCK-13 | 7 |

## Предложения

_Все предложения обработаны._

## Отвергнутые предложения

_Отвергнутых предложений нет._
