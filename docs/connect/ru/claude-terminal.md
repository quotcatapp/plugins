# Claude в терминале

[English](../en/claude-terminal.md) · **Русский**

Для `claude` в терминале. Для приложения Claude: [Приложение Claude](claude-desktop.md).

Для вкладки **Chat**: [Чат Claude](claude-chat.md).

Для плагинов нужна платная подписка Claude: Pro, Max, Team или Enterprise. Репозиторий `quotcatapp/plugins` должен быть публичным.

## Установить

В терминале выполните по очереди:

```bash
claude plugin marketplace add quotcatapp/plugins
```

```bash
claude plugin install quotcat@quotcat-plugins
```

Сообщение `SSH not configured, cloning via HTTPS` ошибкой не является.

## Войти в Quotcat

1. Запустите `claude` и введите `/mcp`.
2. Стрелкой вниз выберите `plugin:quotcat:quotcat` (он в конце списка) и нажмите Enter.
3. Выберите **Authenticate**.
4. В браузере войдите в Quotcat, проверьте рабочее пространство и подтвердите.
5. Вернитесь в терминал: статус `connected`. Спросите: «Покажи мои каталоги». Появится список ваших каталогов.

## В приложении Claude

Плагин, установленный через терминал, доступен и в приложении Claude, во вкладке **Code**. Устанавливать его там ещё раз не нужно.

## Обновить

```bash
claude plugin marketplace update quotcat-plugins
```

Затем закройте `claude` (`/exit`) и запустите заново.

## Выключить и удалить

```bash
claude plugin disable quotcat@quotcat-plugins
```

```bash
claude plugin marketplace remove quotcat-plugins
```

Вторая команда удаляет и плагин. Вход в Quotcat сбрасывается в `/mcp`: выберите `plugin:quotcat:quotcat`, затем **Clear authentication**.

## Если не работает

| Что видите | Что делать |
| --- | --- |
| Нет `plugin:quotcat:quotcat` в `/mcp` | Закройте `claude` (`/exit`), запустите заново. Если не помогло: `claude plugin marketplace update quotcat-plugins` и снова запустите `claude` |
| Статус `needs sign-in` | Выберите сервер, затем **Authenticate** |
| В меню **Re-authenticate**, а не **Authenticate** | Вход уже выполнен. Чтобы войти заново, выберите **Re-authenticate** или **Clear authentication** |
| Не удаётся добавить marketplace | Проверьте, что репозиторий публичный, и повторите команду |
