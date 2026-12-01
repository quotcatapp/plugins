# Codex in a terminal

[English](codex-terminal.md) · [Русский](../ru/codex-terminal.md)

For `codex` in a terminal. For the ChatGPT app: [ChatGPT app](codex-desktop.md).

The `quotcatapp/plugins` repository must be public.

## Install

In a terminal run, one after the other:

```bash
codex plugin marketplace add quotcatapp/plugins
```

```bash
codex plugin add quotcat@quotcat-plugins
```

## Sign in to Quotcat

1. Run:

   ```bash
   codex mcp login quotcat
   ```

2. The browser opens. Sign in to Quotcat, check the workspace and confirm.
3. The terminal prints `Successfully logged in to MCP server 'quotcat'`.
4. Check the sign-in: `codex mcp list`. In the `Auth` column `quotcat` shows `OAuth`.
5. Start `codex` and ask: "Show my catalogs". A list of your catalogs appears.

## Update

```bash
codex plugin marketplace upgrade
```

```bash
codex plugin add quotcat@quotcat-plugins
```

Then close `codex` and start it again.

## Turn off and remove

If you also want to reset the sign-in, first run:

```bash
codex mcp logout quotcat
```

Then remove the plugin and the marketplace:

```bash
codex plugin remove quotcat@quotcat-plugins
```

```bash
codex plugin marketplace remove quotcat-plugins
```

## If it does not work

| What you see | What to do |
| --- | --- |
| In `codex mcp list` the `Auth` column of `quotcat` shows `Not logged in` | `codex mcp login quotcat` |
| Codex says there are no Quotcat tools | Check `codex mcp list`: `quotcat` must be `enabled` and `OAuth`. If not, sign in (section "Sign in to Quotcat"). Then start `codex` again |
| `codex plugin list` prints a very long list | Show only the marketplace you need: `codex plugin list --marketplace quotcat-plugins` |
| `codex mcp list` shows two lines with the Quotcat address | You added one of them by hand earlier. Remove it: `codex mcp remove <name>`, where `<name>` comes from `codex mcp list` (not `quotcat`) |
