# Widgetis MCP: віджети магазину на Хорошоп через AI-агента

[Widgetis](https://widgetis.com/?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) робить готові віджети для інтернет-магазинів на Хорошоп (Horoshop): смугу «до безкоштовної доставки залишилось N грн», рекомендації в кошику, акцію 1+1=3, таймери, попапи, значки довіри та інші. Цей MCP-сервер дає AI-агенту (ChatGPT, Claude.ai, Claude Code, Cursor, VS Code або інший MCP-клієнт з HTTP-транспортом) дії власника магазину з кабінету Widgetis: увімкнути віджет, змінити колір, текст чи поріг.

*English version below.*

```
Ви: «Увімкни смугу безкоштовної доставки і зроби її зеленою»
Агент ──▶ agents.widgetis.com/mcp ──▶ кабінет Widgetis ──▶ віджет на сайті оновлено
```

Адреса сервера одна для всіх клієнтів: `https://agents.widgetis.com/mcp`. Нічого встановлювати не треба, сервер працює у нас.

| Клієнт | Як увійти |
| --- | --- |
| ChatGPT і Claude.ai у браузері | акаунтом Widgetis, ключ не потрібен |
| Claude Code, Cursor, VS Code та інші | ключем `wgt_site_` з кабінету |

## Які віджети є

| Віджет | Що бачить покупець |
| --- | --- |
| [Безкоштовна доставка](https://widgetis.com/widgets/cart-goal?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | «До безкоштовної доставки залишилось N грн» у кошику |
| [Рекомендації в кошику](https://widgetis.com/widgets/cart-recommender?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | супутні товари, які можна додати одним натисканням |
| [Дата доставки](https://widgetis.com/widgets/delivery-date?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | орієнтовний день доставки на картці товару |
| [Акція 1+1=3](https://widgetis.com/widgets/one-plus-one?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | найдешевший із трьох товарів за 1 грн |
| [Передоплата Monobank і LiqPay](https://widgetis.com/widgets/mono-prepay?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | накладений платіж з частковою передоплатою |
| [Липка кнопка «Купити»](https://widgetis.com/widgets/sticky-buy-button?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | кнопка лишається на екрані телефона |
| [Попапи](https://widgetis.com/widgets/popups?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | купон, таймер або нагадування про кошик у вікні |
| [Фото-відео відгуки](https://widgetis.com/widgets/photo-video-reviews?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | фото покупців під товаром |

Усі віджети: [widgetis.com/widgets](https://widgetis.com/widgets?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo). Подивитися їх на своєму магазині без реєстрації: [widgetis.com/free-demo](https://widgetis.com/free-demo?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo).

Widgetis працює лише з магазинами на Хорошоп і не є частиною цієї платформи. Один віджет безкоштовний назавжди.

## Що вміє

| Інструмент | Дія | Що робить |
| --- | --- | --- |
| `get_my_site` | читає | Ваш магазин: домен, чи стоїть скрипт Widgetis на сторінках, які віджети є |
| `describe_widget` | читає | Як працює віджет і які налаштування та тексти можна змінити |
| `get_widget` | читає | Поточний стан віджета: увімкнений чи ні, налаштування, тексти |
| `enable_widget` | змінює | Увімкнути віджет на сайті |
| `disable_widget` | змінює | Вимкнути віджет (налаштування зберігаються) |
| `update_widget_config` | змінює | Змінити налаштування: кольори, поріг, позицію, умови показу |
| `set_widget_translations` | змінює | Змінити тексти віджета для однієї мови (ua, ru, en) |

Кожна зміна перевіряється за схемою віджета ще до збереження. Агент не може записати поле, якого немає, або значення поза межами. Покупці бачать зміну зазвичай протягом хвилини.

## Що можна змінити на якому тарифі

| Тариф | Що змінює агент |
| --- | --- |
| Free | Кольори й тексти віджетів, а в деяких ще головне число: мінімальну суму замовлення, день доставки |
| Pro і Max | Усе, що власник змінює в кабінеті: також суму безкоштовної доставки, форму, шрифт, місце на сторінці, умови показу |

Скільки віджетів увімкнено одночасно, задає тариф. На Free суму безкоштовної доставки Ви змінюєте самі в кабінеті. Попапи, передоплату і SMS-підтвердження через агента не налаштувати, з ними допоможе [підтримка](https://t.me/widgetis).

## Як підключити

Спочатку зареєструйтесь на [widgetis.com](https://widgetis.com/?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) і додайте свій магазин на Хорошоп.

### ChatGPT

1. Відкрийте [chatgpt.com/plugins](https://chatgpt.com/plugins), натисніть **Add**, потім **Add custom MCP server**.
2. Name: **Widgetis**. Connection: **Server URL**, адреса `https://agents.widgetis.com/mcp`. Authentication: **OAuth**.
3. Поставте галочку **I understand and want to continue** і натисніть **Create as a plugin**.
4. Натисніть **Connect Widgetis**, увійдіть в акаунт Widgetis, оберіть магазин і натисніть **«Дозволити»**.

Немає пункту «Add custom MCP server»? Ваш тариф ChatGPT або адміністратор робочого простору не дозволяє власні підключення. Тоді підключіть Claude.ai.

### Claude.ai

1. Відкрийте [claude.ai/settings/connectors](https://claude.ai/settings/connectors), натисніть **Add**, потім **Add custom connector**.
2. Назва: **Widgetis**, адреса `https://agents.widgetis.com/mcp`.
3. Натисніть **Connect**, оберіть магазин і натисніть **«Дозволити»**.

Адресу вставляйте точно: зайва крапка чи пробіл у кінці ламає підключення. Покроково: [Як підключити ChatGPT і Claude до магазину на Хорошоп](https://widgetis.com/blog/pidklyuchyty-chatgpt-claude-do-horoshop?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo).

### Claude Code, Cursor, VS Code: створіть ключ

1. У кабінеті відкрийте сторінку віджетів, картка **«Ключ для AI-агента»**, кнопка **«Створити ключ»**. Ключ доступний на всіх тарифах, і на безкоштовному Free теж.

   ![Картка «Ключ для AI-агента» в кабінеті Widgetis: адреса сервера для ChatGPT і Claude.ai та кнопка «Створити ключ»](docs/images/agent-key-create.png)

2. Скопіюйте ключ одразу: кабінет показує його один раз. Ключ починається з `wgt_site_` і діє 90 днів. Поруч готові команда для Claude Code і налаштування для Cursor, кнопка «Скопіювати» бере їх разом із ключем.

   ![Створений ключ: команда для Claude Code і налаштування для Cursor](docs/images/agent-key-issued.png)

   <details><summary>Те саме на телефоні</summary>

   <img src="docs/images/agent-key-phone.png" alt="Картка ключа в кабінеті Widgetis на телефоні" width="320">

   </details>

3. Додайте сервер у свій клієнт.

**Claude Code**

```bash
claude mcp add --scope user --transport http widgetis https://agents.widgetis.com/mcp \
  --header "Authorization: Bearer wgt_site_ВАШ_КЛЮЧ"
```

**Cursor** (`~/.cursor/mcp.json`) та інші клієнти з `mcpServers`:

```json
{
  "mcpServers": {
    "widgetis": {
      "type": "http",
      "url": "https://agents.widgetis.com/mcp",
      "headers": { "Authorization": "Bearer wgt_site_ВАШ_КЛЮЧ" }
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "widgetis": {
      "type": "http",
      "url": "https://agents.widgetis.com/mcp",
      "headers": { "Authorization": "Bearer wgt_site_ВАШ_КЛЮЧ" }
    }
  }
}
```

Покрокова інструкція: [AI-агент для віджетів Хорошоп](https://widgetis.com/blog/ai-agent-dlya-vidzhetiv-horoshop?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo).

## Приклади запитів агенту

- «Які віджети зараз увімкнені на моєму сайті?»
- «Увімкни смугу безкоштовної доставки, колір зелений»
- «Постав поріг безкоштовної доставки 2000 грн» (Pro і Max)
- «Зміни текст липкої кнопки на "Купити зараз" для української та російської версій»
- «Вимкни таймер акції, акція закінчилась»

## Безпека

- Ключ або підключення діє лише для одного магазину. Інші магазини, тариф, оплата й пошта акаунта для агента закриті.
- Інструменти позначено як «читає» або «змінює», тому ChatGPT і Claude.ai питають Вашу згоду перед зміною.
- Підключення ChatGPT і Claude.ai видно в кабінеті серед ключів. Ключ або підключення можна відкликати будь-коли, доступ зникає одразу.
- На одному магазині до 5 активних ключів разом із підключеннями.
- Сервер не зберігає ключ: кожен запит несе свій ключ і йде лише до API Widgetis.
- Ліміти: 120 запитів на хвилину з одного ключа; після 10 невірних ключів адреса блокується на 10 хвилин.

## Посилання

- Сайт: [widgetis.com](https://widgetis.com/?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo)
- Каталог віджетів: [widgetis.com/widgets](https://widgetis.com/widgets?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo)
- Тарифи: [widgetis.com/pricing](https://widgetis.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo)
- Підтримка: [Telegram @widgetis](https://t.me/widgetis), hello@widgetis.com

---

## English

**Widgetis MCP server** lets an AI agent manage the widgets of an online store on [Horoshop](https://horoshop.ua), a Ukrainian e-commerce platform. [Widgetis](https://widgetis.com/?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) provides ready-made store widgets: a free-shipping progress bar, cart recommendations, a 1+1=3 promotion, countdown timers, popups, trust badges and more.

The server is hosted at `https://agents.widgetis.com/mcp` (streamable HTTP). It exposes seven tools. Read-only: `get_my_site`, `describe_widget`, `get_widget`. Writing: `enable_widget`, `disable_widget`, `update_widget_config`, `set_widget_translations`. Every write is validated against the widget's JSON Schema before it is saved.

### Widgets for Horoshop stores

| Widget | What the shopper sees |
| --- | --- |
| [Free Shipping Goal](https://widgetis.com/widgets/cart-goal?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | how much is left to free shipping, in the cart |
| [Cart recommendations](https://widgetis.com/widgets/cart-recommender?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | related products to add with one tap |
| [Delivery Date](https://widgetis.com/widgets/delivery-date?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | the estimated delivery day on the product page |
| [1+1=3 Deal](https://widgetis.com/widgets/one-plus-one?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | the cheapest of three products for 1 UAH |
| [Monobank and LiqPay prepayment](https://widgetis.com/widgets/mono-prepay?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | cash on delivery with a partial prepayment |
| [Sticky Buy Button](https://widgetis.com/widgets/sticky-buy-button?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | the buy button stays on the phone screen |
| [Popups](https://widgetis.com/widgets/popups?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | a coupon, a timer or a cart reminder in a window |
| [Photo & Video Reviews](https://widgetis.com/widgets/photo-video-reviews?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo) | buyer photos under the product |

All widgets: [widgetis.com/widgets](https://widgetis.com/widgets?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo). See them on your own store without sign-up: [widgetis.com/free-demo](https://widgetis.com/free-demo?utm_source=github&utm_medium=referral&utm_campaign=mcp-repo).

Widgetis works only with stores on Horoshop and is not part of the platform. One widget is free forever.

### Connect ChatGPT or Claude.ai (OAuth, no key)

- **ChatGPT:** [chatgpt.com/plugins](https://chatgpt.com/plugins) → **Add** → **Add custom MCP server**, Server URL `https://agents.widgetis.com/mcp`, authentication **OAuth**. If the item is missing, your ChatGPT plan or workspace admin does not allow custom servers.
- **Claude.ai:** [claude.ai/settings/connectors](https://claude.ai/settings/connectors) → **Add** → **Add custom connector**, the same URL, then **Connect**.

Sign in to Widgetis, pick one store and press «Дозволити» (Allow). Paste the URL exactly: a trailing dot or space breaks the connection.

### Connect Claude Code, Cursor or VS Code (key)

Create a key in the Widgetis cabinet: widgets page, card «Ключ для AI-агента», button «Створити ключ», on every plan including Free. The key is shown once and works for 90 days. Next to it are a ready command for Claude Code and a config for Cursor:

![The issued key with the Claude Code command and the Cursor config](docs/images/agent-key-issued.png)

```bash
claude mcp add --scope user --transport http widgetis https://agents.widgetis.com/mcp \
  --header "Authorization: Bearer wgt_site_YOUR_KEY"
```

### What the agent can change

| Plan | Fields |
| --- | --- |
| Free | Colours and texts, plus the key number of some widgets (minimum order sum, delivery day) |
| Pro and Max | Everything the owner edits in the cabinet: also the free-shipping sum, form, font, position, display rules |

The plan also sets how many widgets are on at once. Popups, prepayment and SMS confirmation are not available to the agent. A key or a connection works for one store only and can be revoked in the cabinet at any time. The server keeps no credentials.

The cabinet, the widgets and the support are in Ukrainian. Questions: hello@widgetis.com or [Telegram @widgetis](https://t.me/widgetis).

## License

The documentation in this repository is published under the MIT License, see [LICENSE](LICENSE).
