# Selectel Chat

Небольшой учебный чат с веб‑клиентом на Angular и сервером Socket.IO на CoffeeScript. Проект состоит из двух частей:

- `chat-app` — фронтенд (Angular 8).
- `socket` — сервер сообщений (Socket.IO, CoffeeScript).

## Быстрый старт

### Предварительные требования

- Node.js 18+ (рекомендуется) и npm.

### Установка зависимостей

Установите зависимости в корне проекта, чтобы были доступны вспомогательные скрипты:

```bash
npm install
```

```bash
npm run dep
```

Скрипт установит зависимости и для сервера, и для клиента.

### Запуск приложения

```bash
npm run app:start
```

Что будет запущено:

- Socket.IO сервер на `http://localhost:3000`.
- Angular‑приложение на `http://localhost:8080`.

## Скрипты npm

В корне проекта доступны следующие команды:

- `npm run dep` — установка зависимостей в `socket` и `chat-app`.
- `npm run socket` — старт сервера Socket.IO (`socket/server.coffee`).
- `npm run chat-app` — старт Angular‑клиента (порт 8080, с автооткрытием браузера).
- `npm run app:start` — параллельный запуск сервера и клиента.

## Архитектура и структура

```
.
├── chat-app/          # Angular SPA
├── socket/            # Socket.IO сервер
└── README.md
```

### Клиент (`chat-app`)

- Главный модуль и маршруты: `src/app/app.module.ts`.
- Корневой компонент: `src/app/app.component.ts`.
- Основные представления:
  - Список комнат: `RoomsViewComponent`.
  - Комната: `RoomItemComponent`.
  - Настройки: `SettingsViewComponent`.
- Боковая панель и действия: `SideViewComponent`.
- Модальные формы:
  - Создание комнаты: `RoomCreateComponent`.
  - Изменение имени: `UserModelComponent`.
- Коммуникация с сервером и потоками событий: `SocketIoService`.
- Работа с session/local storage и cookies: `StorageService`.

#### Маршрутизация

| Маршрут | Назначение |
| --- | --- |
| `/rooms-view` | список комнат |
| `/rooms-view/:id` | просмотр комнаты и сообщений |
| `/settings-view` | настройки профиля |

#### Клиентские сценарии

- **Создать комнату**: открытие модального окна, `SocketIoService.createRoom()`.
- **Войти в комнату**: `SocketIoService.joinRoom()`, запись id комнаты в session storage.
- **Выйти из комнаты**: `SocketIoService.leaveRoom()`, удаление id из session storage.
- **Отправить сообщение**: `SocketIoService.sendMessage()`.
- **Сменить имя**: `SocketIoService.setName()` и сохранение в session storage.

#### Хранилище

`StorageService` использует префикс `sl-` для ключей и работает с `sessionStorage` по умолчанию. Основные ключи:

- `sl-user` — модель пользователя (`{ id, name }`).
- `sl-rooms` — список id комнат, в которые пользователь уже заходил.

### Сервер (`socket`)

Сервер полностью хранит состояние в памяти процесса:

- `USERS` — коллекция пользователей.
- `ROOMS` — коллекция комнат, внутри которых есть `messages` и `users`.

#### Модели

- **User**: `{ id, name }`.
- **Room**: `{ id, owner, name }` + коллекции `messages`, `users`.
- **Message**: `{ id, room, user, body, createdAt }`.

#### События Socket.IO

**Сервер ➜ Клиент**

- `entered` — первичная модель пользователя.
- `users:added`, `users:changed`, `users:removed` — обновления списка пользователей.
- `rooms:added`, `rooms:changed`, `rooms:removed` — обновления списка комнат.
- `room:users:added`, `room:users:removed` — пользователи внутри комнаты (с id комнаты).
- `room:messages:added` — новые сообщения (с id комнаты).

**Клиент ➜ Сервер**

- `setName(name)` — изменить имя пользователя.
- `createRoom(name)` — создать комнату.
- `joinRoom(roomId)` — войти в комнату.
- `leaveRoom(roomId)` — выйти из комнаты.
- `sendMessage(roomId, body)` — отправить сообщение.

## Полезные заметки

- Сервер не использует базу данных — все данные очищаются при перезапуске.
- При выходе последнего пользователя комната удаляется.
- Клиент автоматически очищает session storage при старте приложения.
