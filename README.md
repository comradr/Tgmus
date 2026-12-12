# Tgmus

Музыкальный плеер для Android на базе Telegram.

- вход в аккаунт Telegram (экран авторизации, состояния входа) через **TDLib**;
- единая точка работы с Telegram: клиент `TelegramClient` отдаёт состояние авторизации и обновления через Kotlin Flow;
- интерфейс на Jetpack Compose (Material 3), MVVM (`ViewModel` на экран);
- сборка в CI (`.github/workflows/build.yml`).

## Стек

Kotlin · Jetpack Compose · Coroutines/Flow · TDLib · GitHub Actions

## Статус

Ранний прототип: авторизация и главный экран.
