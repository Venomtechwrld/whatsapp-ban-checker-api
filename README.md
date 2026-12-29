<div align="center">

<h1>𝐕𝐄𝐍𝐎𝐌 𝐁𝐀𝐍 𝐂𝐇𝐄𝐂𝐊𝐄𝐑 API</h1>

<h3>WhatsApp Account Status API by VENOM TECH WRLD</h3>

<p>One focused API. One job, done well: <strong>check the account status of a WhatsApp number.</strong></p>

<a href="https://github.com/Venomtechwrld/whatsapp-ban-checker-api"><img alt="API Docs" src="https://img.shields.io/badge/API_DOCUMENTATION-2563EB?style=for-the-badge"></a> <a href="https://check.venomtechwrld.name.ng"><img alt="Check a Number" src="https://img.shields.io/badge/CHECK_A_NUMBER-2563EB?style=for-the-badge&amp;logo=whatsapp&amp;logoColor=white"></a> <a href="https://t.me/venom_mod_bot"><img alt="Telegram Bot" src="https://img.shields.io/badge/TELEGRAM_BOT-2563EB?style=for-the-badge&amp;logo=telegram&amp;logoColor=white"></a> <a href="https://t.me/venom_mod_bot/check"><img alt="Mini App" src="https://img.shields.io/badge/MINI_APP-2563EB?style=for-the-badge&amp;logo=telegram&amp;logoColor=white"></a>

</div>

---

## What it does

Send a full international WhatsApp number and get its account status back — whether the number is on WhatsApp, whether the account is active or restricted, and the status details your app needs to show a clear result to your users.

This is the same checker that powers **𝐕𝐄𝐍𝐎𝐌 𝐁𝐀𝐍 𝐂𝐇𝐄𝐂𝐊𝐄𝐑** on Telegram, the web and Android.

## Quick start

**Documentation:** [github.com/Venomtechwrld/whatsapp-ban-checker-api](https://github.com/Venomtechwrld/whatsapp-ban-checker-api) · Full project: [github.com/Venomtechwrld/venom-ban-checker](https://github.com/Venomtechwrld/venom-ban-checker)

```http
POST https://api.venomtechwrld.name.ng/check/status
Content-Type: application/json
```

```json
{ "number": "+1234567890" }
```

### JavaScript

```js
const res = await fetch("https://api.venomtechwrld.name.ng/check/status", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ number: "+1234567890" }),
});
const data = await res.json();
console.log(data);
```

### Python

```python
import requests

res = requests.post(
    "https://api.venomtechwrld.name.ng/check/status",
    json={"number": "+1234567890"},
)
print(res.json())
```

### cURL

```bash
curl -X POST https://api.venomtechwrld.name.ng/check/status \
  -H "Content-Type: application/json" \
  -d '{"number":"+1234567890"}'
```

## Free — optional free API key

The API is **completely free: no key required, no signup to check.** Just send the number. For a higher limit, [sign in with Google or email](https://api.venomtechwrld.name.ng/dashboard) to get a free API key.

```bash
curl -X POST https://api.venomtechwrld.name.ng/check/status \
  -H "content-type: application/json" \
  -d '{"number":"+1234567890"}'
```

Fair-use limits only, to prevent abuse: 30 requests/minute per IP and
10 requests/minute per number checked. Questions:
**[api@venomtechwrld.name.ng](mailto:api@venomtechwrld.name.ng)** or see the
[API documentation on GitHub](https://github.com/Venomtechwrld/whatsapp-ban-checker-api).

## Rules of use

- Use a full international number with country code, for example `+1234567890`.
- Only check numbers you own or have permission to check.
- Do not use this API to harass, spam or mass-report other people.

## Use 𝐕𝐄𝐍𝐎𝐌 𝐁𝐀𝐍 𝐂𝐇𝐄𝐂𝐊𝐄𝐑

| Where | Link |
|---|---|
| 🌐 Website | [check.venomtechwrld.name.ng](https://check.venomtechwrld.name.ng) |
| 🤖 Telegram bot | [@venom_mod_bot](https://t.me/venom_mod_bot) |
| 📱 Telegram Mini App | [Open Mini App](https://t.me/venom_mod_bot/check) |
| 📲 Android app | [app.venomtechwrld.name.ng](https://app.venomtechwrld.name.ng) · [Download latest app](https://check.venomtechwrld.name.ng/download) |
| 📣 Official channel | [@number_venom](https://t.me/number_venom) |
| ✉️ API support | [api@venomtechwrld.name.ng](mailto:api@venomtechwrld.name.ng) |
| ✉️ Support | [support@venomtechwrld.name.ng](mailto:support@venomtechwrld.name.ng) |

## More from VENOM TECH WRLD

- **Emoji ID Studio** — premium emoji & sticker IDs for Telegram: [@custom_emoji_id_robot](https://t.me/custom_emoji_id_robot)
- **NOVA** — our WhatsApp bot project: [github.com/Venomtechwrld/NOVA](https://github.com/Venomtechwrld/NOVA)
- **Website Scraper Bot** — browser-visible website content from Telegram *(in development)*
- **Angel Rina** — friendly Telegram assistant bot *(coming soon)*
- **Domain services & WhatsApp/Telegram tools** — check, app, API, pair, CDN and download
- **All services:** [venomtechwrld.name.ng](https://venomtechwrld.name.ng)

---

*This independent project by **VENOM TECH WRLD** is not affiliated with WhatsApp or Meta.*
