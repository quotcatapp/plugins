# Claude chat

[English](claude-chat.md) · [Русский](../ru/claude-chat.md)

For the **Chat** tab of the Claude app. For the **Code** tab: [Claude app](claude-desktop.md).

Plugins need a paid Claude plan: Pro, Max, Team or Enterprise. The `quotcatapp/plugins` repository must be public.

## Install

1. In the side menu of the app, open **Plugins**.
2. Click **Add**, then **Add marketplace**, then **Add from a repository**.
3. In the **URL** field enter `quotcatapp/plugins` and choose the line **Use "quotcatapp/plugins"**.
4. Find `Quotcat` in the list and open its card.

## Sign in to Quotcat

1. In the plugin card, in the **Connectors** section, click **Connect** next to `quotcat`.
2. In the **Add custom connector** window click **Continue**.
3. In the next window change nothing (**Sign in now** and **Register automatically** are selected) and click **Add**.
4. On the "Finish connecting a connector?" page click **Continue connecting**.
5. In the browser sign in to Quotcat, check the workspace and confirm.
6. The plugin card shows **Added** and **Connected**. The **Finish setup** button disappears by itself.
7. Start a new chat and ask: "Show my catalogs". A list of your catalogs appears.

## Update

Open the Quotcat card in **Plugins** and click **Update**. After the update start a new chat.

## Turn off and remove

Open the Quotcat card in **Plugins**, click **...**, then **Remove**. The `quotcat` connection (Custom connector) stays in the **Plugins** list: open its **...** and remove it separately if you no longer need it.

## If it does not work

| What you see | What to do |
| --- | --- |
| "Marketplace source format is invalid" when adding | Close the window. **Add**, **Manage marketplaces**: if `quotcat-plugins` is already there, click **...**, **Check for updates**. If the plugin is still not in the list, click **...**, **Remove** and add it again from step 2 |
| `quotcat` shows **Not connected** in the card | Click **Connect** and follow "Sign in to Quotcat" |
| "No Quotcat tools" in the chat | Open the Quotcat card in **Plugins** and check that `quotcat` is **Connected**. If not, click **Connect**. Then start a new chat |
