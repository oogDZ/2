---
description: Архитектура системы — карта сервисов, связи, потоки, домены
standard: specs/.instructions/docs/overview/standard-overview.md
standard-version: v1.1
---

# Архитектура системы

## Назначение системы

Pomodoro Timer — standalone веб-приложение для личного управления временем по технике Pomodoro. Пользователь запускает таймер обратного отсчёта с автоматическим чередованием рабочих интервалов (25 мин) и перерывов (короткий 5 мин, длинный 15 мин после 4 помодоро). Приложение работает без бэкенда: все данные хранятся в localStorage браузера, сетевых запросов нет. Поддерживаются звуковые и браузерные уведомления при завершении интервала, восстановление состояния после перезагрузки страницы.

## Карта сервисов

Система состоит из одного сервиса — `pomodoro-timer`. Сервис реализует полный жизненный цикл помодоро-таймера в браузере: управление состоянием через Zustand persist, Date-based расчёт времени, интеграция с browser APIs (localStorage, Notification API, Page Visibility API).

| Сервис | Зона ответственности | Критичность | Владеет данными | Ключевые API |
|--------|---------------------|-------------|----------------|-------------|
| pomodoro-timer | Помодоро-таймер: отсчёт, чередование интервалов, уведомления, настройки | critical-low | localStorage: pomodoro-timer-store | — (SPA, нет HTTP API) |

```mermaid
graph TD
    subgraph "Core"
        PT["pomodoro-timer"]
    end
    subgraph "Browser Storage"
        LS[("localStorage")]
    end
    subgraph "Browser APIs"
        NOTIF["Notification API"]
        VIS["Page Visibility API"]
    end

    PT -->|"read/write: состояние и настройки"| LS
    PT -->|"requestPermission / показ уведомления"| NOTIF
    PT -->|"visibilitychange: пересчёт delta"| VIS
```

## Связи между сервисами

Система содержит один сервис без межсервисного взаимодействия. `pomodoro-timer` — standalone SPA, все вычисления выполняются в браузере пользователя. Внешние зависимости ограничены browser-native APIs: localStorage (персистентность состояния через Zustand persist middleware), Notification API (браузерные уведомления при завершении интервала), Page Visibility API (корректный пересчёт времени при скрытой вкладке). Сетевых запросов нет, бэкенда нет.

| Источник | Приёмник | Протокол | Назначение | Паттерн |
|----------|---------|----------|-----------|---------|
| pomodoro-timer | localStorage | Browser API | Персистентность состояния таймера и настроек | sync, read/write |
| pomodoro-timer | Notification API | Browser API | Браузерные уведомления при завершении интервала | async, fire-and-forget |
| pomodoro-timer | Page Visibility API | Browser API | Отслеживание видимости вкладки для пересчёта delta | sync, event-listener |

При добавлении нового сервиса: если он взаимодействует с `pomodoro-timer` — добавить строку в таблицу связей и обновить mermaid-схему. Если сервис вводит бэкенд — это CONFLICT (противоречит архитектурному решению "без бэкенда").

## Сквозные потоки

Ниже описаны ключевые сценарии жизненного цикла таймера. Отобраны потоки, покрывающие основные бизнес-функции: старт с первым взаимодействием пользователя, завершение интервала с переходом фаз, восстановление состояния при перезагрузке. Участники — пользователь и `pomodoro-timer` (включая browser APIs).

### Старт таймера (первое взаимодействие)

**Участники:** пользователь, pomodoro-timer

```
1. пользователь -> pomodoro-timer: нажатие кнопки "Старт" (UI-событие)
2. pomodoro-timer: если !hasInteracted — запросить разрешение Notification API, установить hasInteracted = true
3. pomodoro-timer -> Notification API: Notification.requestPermission() (Browser API)
4. pomodoro-timer: записать startedAt = Date.now(), isRunning = true
5. pomodoro-timer -> localStorage: persist-запись состояния через Zustand (Browser API)
6. pomodoro-timer: запустить setInterval(1000), вычислять timeRemaining = Math.ceil((endTime - Date.now()) / 1000)
7. pomodoro-timer: обновлять document.title = "MM:SS — Pomodoro" при каждом тике
```

**Ключевые контракты:**
- Шаг 2–3: см. [pomodoro-timer.md#usenotifications](../pomodoro-timer.md#usenotifications)
- Шаг 5: см. [pomodoro-timer.md#timerstore](../pomodoro-timer.md#timerstore)

### Завершение интервала и переход фазы

**Участники:** pomodoro-timer, пользователь

```
1. pomodoro-timer: timeRemaining достигает 0 (тик setInterval)
2. pomodoro-timer -> Notification API: показать browser notification (если permission === "granted") (Browser API)
3. pomodoro-timer: воспроизвести HTML <audio> — только если hasInteracted === true
4. pomodoro-timer: определить следующую фазу через phaseTransition(currentPhase, pomodoroCount)
   — work → pomodoroCount += 1; если pomodoroCount === 4 → pomodoroCount = 0, фаза longBreak; иначе shortBreak
   — shortBreak / longBreak → фаза work
5. pomodoro-timer -> localStorage: persist-запись нового состояния (Browser API)
6. если autoStart === true: запустить следующий интервал (→ Шаг 4 потока "Старт таймера")
7. если autoStart === false: isRunning = false, ждать нажатия "Старт"
8. pomodoro-timer -> пользователь: обновить UI (MM:SS, фаза, счётчик помодоро)
```

**Ключевые контракты:**
- Шаг 4: см. [pomodoro-timer.md#phasetransition](../pomodoro-timer.md#phasetransition)
- Шаг 5: см. [pomodoro-timer.md#timerstore](../pomodoro-timer.md#timerstore)

### Восстановление состояния при перезагрузке страницы

**Участники:** пользователь, pomodoro-timer

```
1. пользователь: перезагружает страницу (F5 / закрыл и открыл вкладку)
2. pomodoro-timer: монтирование — Zustand persist десериализует состояние из localStorage
3. pomodoro-timer -> localStorage: чтение ключа pomodoro-timer-store (Browser API)
4. pomodoro-timer: если данные валидны и isRunning === true и startedAt !== null:
   elapsed = Math.floor((Date.now() - startedAt) / 1000)
   timeRemaining = timeRemaining_from_store - elapsed
5. если timeRemaining <= 0: выполнить завершение интервала (→ поток "Завершение интервала и переход фазы")
6. если timeRemaining > 0: обновить startedAt = Date.now(), запустить setInterval
7. если данные невалидны: применить значения по умолчанию (workDuration=25, shortBreakDuration=5, longBreakDuration=15, autoStart=false)
8. pomodoro-timer -> пользователь: отрисовать восстановленное состояние
```

**Ключевые контракты:**
- Шаг 2–3: см. [pomodoro-timer.md#timerstore](../pomodoro-timer.md#timerstore)
- Шаг 7: см. [pomodoro-timer.md#validateDuration](../pomodoro-timer.md#validateduration)

## Контекстная карта доменов

Домен реализуется одним сервисом (1:1). Внешних зависимостей между доменами нет — система однодоменная. Сервис `pomodoro-timer` самодостаточен: агрегат `Timer` управляет жизненным циклом таймера, Value Object `TimerSettings` содержит настройки длительностей. Доменные события (`IntervalCompleted`, `IntervalSkipped`, `TimerReset`, `SettingsApplied`) обрабатываются внутри одного сервиса.

| Домен | Реализует сервис | Агрегаты | Связь с другими доменами |
|-------|-----------------|----------|------------------------|
| Pomodoro Timer | pomodoro-timer | Timer, TimerSettings (Value Object) | Нет внешних зависимостей — standalone |

**Связи между доменами:**

Домен единственный — межсерверные паттерны DDD (Conformist, ACL, Published Language, Shared Kernel) не применяются. Внутри домена агрегат `Timer` управляет переходами фаз через чистую функцию `phaseTransition` (без зависимости от React/Zustand) — изолированная бизнес-логика.

Если в будущем появится второй сервис (например, бэкенд для статистики) — `pomodoro-timer` станет Published Language (публикует доменные события) или Conformist (принимает модель пользователя из auth без адаптации). Пока этих сценариев нет.

## Shared-код

*Shared-пакеты будут добавлены при появлении переиспользуемого кода между сервисами.*
