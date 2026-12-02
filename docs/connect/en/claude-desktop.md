# Claude app

[English](claude-desktop.md) · [Русский](../ru/claude-desktop.md)

For `claude` in a terminal: [Claude in a terminal](claude-terminal.md).

For the **Chat** tab: [Claude chat](claude-chat.md).

Plugins need a paid Claude plan: Pro, Max, Team or Enterprise. The `quotcatapp/plugins` repository must be public.

## Install

1. In the side menu of the app, open **Plugins**.
2. Click **Add**, then **Add marketplace**, then **Add from a repository**.
3. In the **URL** field enter `quotcatapp/plugins` and choose the line **Use "quotcatapp/plugins"**.
4. Find `Quotcat` in the list and click **Add to this computer**. **Added** appears next to it.

## Sign in to Quotcat

1. Open the **Code** tab and start a new session.
2. Type `/mcp` and send it. Write nothing after `/mcp`.
3. In the **MCP servers** window click **Connect** next to `quotcat`.
4. The app asks "Open mcp-staging.quotalogic.io to authorize quotcat?". Click **OK**.
5. In the browser sign in to Quotcat, check the workspace and confirm.
6. In a new session ask: "Show my catalogs". A list of your catalogs appears.

## Update

1. **Plugins**, **Add**, **Manage marketplaces**, click **...** next to `quotcat-plugins`, then **Check for updates**.
2. Close the window, open the Quotcat card in **Plugins** and click **Update**.
3. Restart the app and start a new session.

## Turn off and remove

Open the Quotcat card in **Plugins**. The switch on the right turns the plugin off. **...**, then **Remove** deletes it.

## If it does not work

| What you see | What to do |
| --- | --- |
| "Marketplace source format is invalid" when adding | Close the window. **Add**, **Manage marketplaces**: if `quotcat-plugins` is already there, click **...**, **Check for updates**. If the plugin is still not in the list, click **...**, **Remove** and add it again from step 2 |
| `Quotcat` is not in the list | Refresh the marketplace: **Add**, **Manage marketplaces**, **...**, **Check for updates** |
| `quotcat` is not in the **MCP servers** window | Update the plugin (section "Update"), restart the app, start a new session |
| "isn't a recognized /mcp action" | Type only `/mcp`, without a server name |
| `/mcp` opens Settings instead of **MCP servers** | Open the session where the **MCP servers** window opened before and type `/mcp` there |
| `/mcp` does not work in the **Chat** tab | Type `/mcp` in the **Code** tab |
