# Connect Quotcat to Alice AI

**English** · [Русский](../ru/alice-act.md)

| Alice version | What you need | How to connect Quotcat |
| --- | --- | --- |
| [Personal Alice AI](#personal-alice-ai) | **Действуй!** with the **Алиса Плюс** add-on. | Create a personal MCP plugin and upload one ZIP with all the skills. |
| [Alice AI for Business in Yandex 360](#alice-ai-for-business-in-yandex-360) | Yandex 360 admin permission to create plugins and skills. | In **Задачи**, create a personal MCP plugin and upload one ZIP with all the skills. |
| [Alice AI Pro for Business in Yandex Cloud](#alice-ai-pro-for-business-in-yandex-cloud) | Yandex Cloud admin access and a workplace with a subscription for the employee. | Upload one ZIP with MCP and skills to **Плагины организации** and add it to the profile. |

## Personal Alice AI

<a name="personal-mcp-plugin-and-skills-zip"></a>

### Connect the plugin

1. Sign in to Quotcat.
2. Open the workspace you want to connect the agent to.
3. In the workspace settings, open **Агенты и доступ** (**Agents and access**) and turn on **Разрешить подключать агентов** (**Allow connecting agents**). You need workspace owner or admin permissions for this step.
4. Open [Alice AI](https://alice.yandex.ru/) and switch to **Действуй!**. This mode requires the **Алиса Плюс** add-on.

   If you see **Получить ранний доступ**, click it and review the permissions Yandex requests for Mail, Disk and Calendar before confirming. [Yandex help](https://alice.yandex.ru/support/ru/assistant/chat/agent-act)

5. Open **Плагины** in the sidebar and click **Создать плагин**.
6. Fill in the basic fields.

   | Field in Alice | Value |
   | --- | --- |
   | **Название** | `Quotcat` |
   | **Описание** | `Work with Quotcat catalogs and proposals.` |
   | **Адрес MCP-сервера** | `https://mcp.quotcat.ru` |

7. Open **Дополнительно** and configure the connection.

   | Field in Alice | Value |
   | --- | --- |
   | **Протокол подключения** | `Streamable HTTP` |
   | **Способ авторизации** | **OAuth** |
   | **Адрес для возврата (Callback URL)** | `https://alice.yandex.ru/plugins/oauth/callback` |
   | **Авторизация OAuth-клиента** | **Автоматически** |
   | **URL авторизации** | `https://mcp.quotcat.ru/authorize` |
   | **URL получения токена** | `https://mcp.quotcat.ru/token` |
   | **Области доступа (Scopes)** (необязательно) | Leave blank |

8. Click **Создать**.
9. Click **Подключить** in the dialog that opens.

   If the **Авторизация может не открыться** dialog appears, click **Продолжить как обычно**.

10. If you are already signed in to Quotcat, the agent connection page opens right away. If you are signed out, you will see a sign-in or registration form. Sign in or create an account.

    On the connection page, check the workspace named in the Alice AI access request. If this is the workspace you want to connect, click **Разрешить**.

11. In Alice, open **Плагины → Мои**. Under **Созданные мной**, check that **Quotcat** appears with a check mark on its icon. In Quotcat, check **Агенты и доступ → Мои подключения** (**My connections**) for **Алиса AI** (**Alice AI**).

### Add skills

1. Download [the skills ZIP](https://raw.githubusercontent.com/quotcatapp/plugins/refs/heads/main/yandex/quotcat-yandex-skills-0.5.88.zip).
2. In Alice, open **Плагины → Навыки**, click **+**, and upload the ZIP as is. The list will show one Quotcat skill with all workflows.

## Alice AI for Business in Yandex 360

### Yandex 360 admin

1. In the organization console, open **Алиса AI для бизнеса → Настройки**. Under **Плагины**, turn on **Создавать и редактировать плагины**.
2. To upload skills, turn on **Навыки → Создавать и редактировать навыки**.

### Yandex 360 employee

Each employee creates their own plugin and signs in to Quotcat with their own account.

#### Connect the plugin

1. Sign in to Quotcat.
2. Open the workspace you want to connect the agent to.
3. In the workspace settings, open **Агенты и доступ** (**Agents and access**) and turn on **Разрешить подключать агентов** (**Allow connecting agents**). You need workspace owner or admin permissions for this step.
4. Open [Alice AI](https://alice.yandex.ru/), select the organization space and switch to **Задачи**.
5. Open **Плагины** in the sidebar and click **+** to the right of the search field.
6. Fill in the basic fields.

   | Field in Alice | Value |
   | --- | --- |
   | **Название** | `Quotcat` |
   | **Описание** | `Work with Quotcat catalogs and proposals.` |
   | **Адрес MCP-сервера** | `https://mcp.quotcat.ru` |
   | **Кому доступен плагин** | **Только мне** (Only me) |

7. Open **Дополнительно** and configure the connection.

   | Field in Alice | Value |
   | --- | --- |
   | **Протокол подключения** | `Streamable HTTP` |
   | **Способ авторизации** | **OAuth** |
   | **Адрес для возврата (Callback URL)** | `https://alice.yandex.ru/plugins/oauth/callback` |
   | **Авторизация OAuth-клиента** | **Автоматически** |
   | **URL авторизации** | `https://mcp.quotcat.ru/authorize` |
   | **URL получения токена** | `https://mcp.quotcat.ru/token` |
   | **Области доступа (Scopes)** (необязательно) | Leave blank |

8. Click **Создать**.
9. Click **Подключить** in the dialog that opens.

   If the **Авторизация может не открыться** dialog appears, click **Продолжить как обычно**.

10. If you are already signed in to Quotcat, the agent connection page opens right away. If you are signed out, you will see a sign-in or registration form. Sign in or create an account.

    On the connection page, check the workspace named in the Alice AI access request. If this is the workspace you want to connect, click **Разрешить**.

11. In Alice, open **Плагины → Мои**. Under **Созданные мной**, check that **Quotcat** appears with a check mark on its icon. In Quotcat, check **Агенты и доступ → Мои подключения** (**My connections**) for **Алиса AI** (**Alice AI**).

#### Add skills

1. Download [the skills ZIP](https://raw.githubusercontent.com/quotcatapp/plugins/refs/heads/main/yandex/quotcat-yandex-skills-0.5.88.zip).
2. In Alice, open **Плагины → Навыки**, click **+**, and upload the ZIP as is. The list will show one Quotcat skill with all workflows.

## Alice AI Pro for Business in Yandex Cloud

Sign in to Quotcat with access to a Quotcat workspace. The workspace owner or an admin turns on **Разрешить подключать агентов** (**Allow connecting agents**) under **Агенты и доступ** (**Agents and access**).

### Yandex Cloud admin

1. Download the [ready-to-upload Yandex Cloud plugin ZIP](https://raw.githubusercontent.com/quotcatapp/plugins/refs/heads/main/yandex/quotcat-yandex-cloud-0.5.88.zip). It contains MCP and all Quotcat skills.
2. With the `ai.workProfiles.admin` role, open [Management in Yandex Cloud](https://aistudio.yandex.ru/manage). In **Плагины организации → Добавить плагин**, enter **Quotcat**, select the ZIP, and click **Добавить**.
3. In **Профили**, open the profile you want to use. Add the package under **Плагины → Плагины организации**, then save the profile.
4. With the `admin` role, in **Рабочие места**, issue the employee a workplace with this profile or assign the profile to an existing workplace. The employee needs an **Алиса AI Про для бизнеса** subscription and a workplace to use the plugin. [Workplaces](https://aistudio.yandex.ru/ru/docs/ai-studio/manage/operations/manage-runtimes)

### Employee using a workplace

1. Open [Alice AI Pro for Business](https://aistudio.yandex.ru/agents) with your organization account and select the workplace with the assigned profile.
2. In the plugin catalog, open **Quotcat**. If Alice asks you to connect Quotcat, sign in with your Quotcat account, check the selected workspace, and approve access.
3. Ask Alice to show the catalogs using **Quotcat** and check that the response lists catalogs from the selected workspace.
