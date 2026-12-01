# Codex в терминале

[English](../en/codex-terminal.md) · **Русский**

Для `codex` в терминале. Для приложения ChatGPT: [Приложение ChatGPT](codex-desktop.md).

Репозиторий `quotcatapp/plugins` должен быть публичным.

## Установить

В терминале выполните по очереди:

```bash
codex plugin marketplace add quotcatapp/plugins
```

```bash
codex plugin add quotcat@quotcat-plugins
```

## Войти в Quotcat

1. Выполните:

   ```bash
   codex mcp login quotcat
   ```

2. Откроется браузер. Войдите в Quotcat, проверьте рабочее пространство и подтвердите.
3. В терминале появится `Successfully logged in to MCP server 'quotcat'`.
4. Проверьте вход: `codex mcp list`. У `quotcat` в колонке `Auth` стоит `OAuth`.
5. Запустите `codex` и спросите: «Покажи мои каталоги». Появится список ваших каталогов.

## Обновить

```bash
codex plugin marketplace upgrade
```

```bash
codex plugin add quotcat@quotcat-plugins
```

Затем закройте `codex` и запустите заново.

## Выключить и удалить

Если нужно сбросить и вход, сначала выполните:

```bash
codex mcp logout quotcat
```

Затем удалите плагин и маркетплейс:

```bash
codex plugin remove quotcat@quotcat-plugins
```

```bash
codex plugin marketplace remove quotcat-plugins
```

## Если не работает

| Что видите | Что делать |
| --- | --- |
| В `codex mcp list` у `quotcat` в колонке `Auth` стоит `Not logged in` | `codex mcp login quotcat` |
| Codex отвечает, что нет инструментов Quotcat | Проверьте `codex mcp list`: `quotcat` должен быть `enabled` и `OAuth`. Если нет, войдите (раздел «Войти в Quotcat»). Затем запустите `codex` заново |
| `codex plugin list` выводит очень длинный список | Покажите только нужный маркетплейс: `codex plugin list --marketplace quotcat-plugins` |
| В `codex mcp list` две строки с адресом Quotcat | Одну из них вы добавили вручную раньше. Удалите её: `codex mcp remove <name>`, где `<name>` берётся из `codex mcp list` (не `quotcat`) |
