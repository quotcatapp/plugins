# Connect to ChatGPT (chat)

Install the Quotcat plugin and Quotcat MCP to use Quotcat in chat. The plugin adds skills, and Quotcat MCP gives ChatGPT access to your company’s data.

## Personal setup

### Install the Quotcat plugin

1. Open the ChatGPT desktop app.
2. Select **Plugins** in the sidebar.
3. Click **Add**, then **Add marketplace**.
4. Enter `quotcatapp/plugins` in **Source**.
5. Leave **Git ref** and **Sparse paths** empty.
6. Click **Add marketplace**.
7. On the **Personal** tab, find **Quotcat Plugins**.
8. Click **+** next to `quotcat`.
9. On the page that opens, sign in with your Quotcat account.
10. Check the company name and confirm access.
11. Wait for the “Quotcat plugin installed” message.

### Install Quotcat MCP

1. Open ChatGPT in your browser. Select the same workspace you use in the desktop app.
2. Select **Plugins** in the sidebar.
3. Click **+** and select **Add custom MCP server**.
4. Enter `Quotcat MCP` as the name.
5. Under **Connection**, enter the server URL `https://mcp.quotcat.ru`.
6. Select **OAuth** for authentication.
7. Read the warning and select **I understand and want to continue**.
8. Click **Create as a plugin**. Check that ChatGPT lists the Quotcat tools.
9. In **Plugins**, open the **Quotcat MCP** card and click **Install**.
10. Click **Connect** and sign in with your Quotcat account.
11. Check that you selected the same company you used to install the Quotcat plugin. Confirm access.
12. Return to the ChatGPT desktop app and start a new chat.
13. Type `@`, select **Quotcat MCP** and send “Show my catalogs”.
14. Check that ChatGPT lists your company’s catalogs.

## Workspace setup

### For workspace admins

**Add the Quotcat plugin**

1. Open **Admin Console** and select your workspace.
2. Open **Plugins → Add → Import marketplace**.
3. Enter `https://github.com/quotcatapp/plugins` in **Source**.
4. Leave **Path** empty.
5. Enter `main` in **Branch, tag, or commit**.
6. Authorize access to the GitHub repository and complete the import.
7. In **Admin Console → Plugins**, open the **Quotcat** card.
8. Under **Installation policy**, select **Available** so members can install the plugin from the workspace tab.

**Add Quotcat MCP**

1. Open ChatGPT in your browser and select your organization’s workspace.
2. Open **Plugins** in the sidebar, click **+** and select **Add custom MCP server**.
3. Enter `Quotcat MCP` as the name.
4. Under **Connection**, enter the server URL `https://mcp.quotcat.ru`.
5. Select **OAuth** for authentication.
6. Read the warning and select **I understand and want to continue**.
7. Click **Create as a plugin**. Check that ChatGPT lists the Quotcat tools.

**Test the connection**

1. In **Plugins**, open the **Quotcat MCP** card and click **Install**.
2. Click **Connect**, sign in with your Quotcat account, check the company and confirm access.
3. Start a new chat, type `@`, select **Quotcat MCP** and send “Show my catalogs”.
4. Check that ChatGPT lists your company’s catalogs.

**Give members access to Quotcat MCP**

1. In **Admin Console**, select your organization’s workspace.
2. In **Plugins**, open the **Quotcat MCP** card.
3. Review the actions members can use and publish the connection to your workspace.
4. Under **Installation policy**, select **Available** for the same members who have access to the Quotcat plugin.

### For workspace members

#### Install the Quotcat plugin

1. Open the ChatGPT desktop app.
2. Open the profile menu and select your organization’s workspace.
3. Open **Plugins** in the sidebar.
4. Select the tab with your organization’s name.
5. Open the **Quotcat** card and click **Install**.
6. On the page that opens, sign in with your Quotcat account.
7. Check the company name and confirm access.
8. Wait for the “Quotcat plugin installed” message.

#### Install Quotcat MCP

1. In the ChatGPT desktop app, open **Plugins**.
2. Select the tab with your organization’s name.
3. Open the **Quotcat MCP** card and click **Install**.
4. Click **Connect** and sign in with your Quotcat account.
5. Check that you selected the same company you used to install the Quotcat plugin.
6. Confirm access and return to ChatGPT.
7. Start a new chat in your organization’s workspace.
8. Type `@` and select **Quotcat MCP**.
9. Send “Show my catalogs”.
10. Check that ChatGPT lists your company’s catalogs.
