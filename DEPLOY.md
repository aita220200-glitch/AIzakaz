# 🚀 Деплой на Glitch + Custom Domain

## Архитектура

```
GitHub (AIzakaz)
  ↓ clone
Glitch (aita220200-glitch.glitch.me)
  ↓ custom domain
aizakaz.com (или любой твой)
```

## Шаг 1. Push в GitHub

В терминале:
```bash
cd "AI Marketplace"
git add .
git commit -m "Initial: AI Market landing"
git branch -M main
git push -u origin main
```

Если спросит логин — введи `aita220200-glitch` и **Personal Access Token** (не пароль).
Создать токен: https://github.com/settings/tokens/new → `repo` scope.

## Шаг 2. Создай проект на Glitch

1. Зайди на [glitch.com](https://glitch.com) под логином **aita220200-glitch**
2. **New Project → Import from GitHub**
3. Вставь: `https://github.com/aita220200-glitch/AIzakaz`
4. Glitch склонирует репо и захостит

Получишь URL вида: `aizakaz.glitch.me` или `aita220200-glitch.glitch.me`

## Шаг 3. Добавь секреты в Glitch

**Это важно** — токен не хранится в коде.

1. На странице проекта Glitch нажми **`.env`** (слева, иконка файлов)
2. Добавь переменные:
   ```
   BOT_TOKEN=8959451874:AAGy9-bOvsu_M3I5ytoHWgpUGnsk_l7-HQk
   CHAT_ID=6505251564
   ```
3. Сохрани

## Шаг 4. Скажи Glitch чтобы читал `.env`

Нужно создать `server.js` (сейчас нет, потому что статика). Добавь в репо:

```js
// server.js
const http = require('http');
const fs = require('fs');
const path = require('path');
const fetch = require('node-fetch'); // npm i node-fetch

const MIME = {
  '.html': 'text/html; charset=utf-8',
  '.js': 'text/javascript; charset=utf-8',
  '.css': 'text/css; charset=utf-8',
  '.json': 'application/json'
};

const server = http.createServer(async (req, res) => {
  // API для заявок — проксирует в Telegram, пряча токен
  if (req.method === 'POST' && req.url === '/api/order') {
    let body = '';
    req.on('data', chunk => body += chunk);
    req.on('end', async () => {
      try {
        const data = JSON.parse(body);
        const msg = data.message;
        const r = await fetch(`https://api.telegram.org/bot${process.env.BOT_TOKEN}/sendMessage`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            chat_id: process.env.CHAT_ID,
            text: msg,
            parse_mode: 'HTML'
          })
        });
        const result = await r.json();
        res.writeHead(result.ok ? 200 : 500, { 'Content-Type': 'application/json' });
        res.end(JSON.stringify(result));
      } catch (e) {
        res.writeHead(500, { 'Content-Type': 'application/json' });
        res.end(JSON.stringify({ ok: false, error: e.message }));
      }
    });
    return;
  }

  // Статика
  let file = req.url === '/' ? '/index.html' : req.url;
  const full = path.join(__dirname, file);
  if (!fs.existsSync(full) || fs.statSync(full).isDirectory()) {
    res.writeHead(404); return res.end('Not found');
  }
  const ext = path.extname(full);
  res.writeHead(200, { 'Content-Type': MIME[ext] || 'text/plain' });
  fs.createReadStream(full).pipe(res);
});

const PORT = process.env.PORT || 3000;
server.listen(PORT, () => console.log(`Server on port ${PORT}`));
```

И `package.json`:
```json
{
  "name": "ai-zakaz",
  "version": "1.0.0",
  "scripts": { "start": "node server.js" },
  "dependencies": {
    "node-fetch": "^2.7.0"
  }
}
```

Glitch установит зависимости автоматически.

## Шаг 5. Переключи index.html на прокси

В `index.html` замени `sendToTelegram()` на fetch к своему API:

```js
async function sendToTelegram(message) {
  const r = await fetch('/api/order', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ message })
  });
  return await r.json();
}
```

Удали `config.js` (он больше не нужен) или оставь как fallback.

## Шаг 6. Custom domain

### Бесплатно через Freenom:
1. Зарегистрируй `.tk` / `.ml` / `.ga` на https://freenom.com
2. У Freenom → **Manage Domain → Manage Freenom DNS**
3. Добавь записи:

| Type | Name | Target | TTL |
|------|------|--------|-----|
| CNAME | @ | `aita220200-glitch.glitch.me` | 3600 |
| CNAME | www | `aita220200-glitch.glitch.me` | 3600 |

### Или через Cloudflare (рекомендую):
1. Купи домен (~$10/год) — Namecheap, Porkbun, GoDaddy
2. На Cloudflare → Add Site → переключи NS-серверы у регистратора
3. DNS → Add Record:
   - CNAME `@` → `aita220200-glitch.glitch.me` (proxied)
   - CNAME `www` → `aita220200-glitch.glitch.me` (proxied)

4. На Glitch → Settings → **Custom Domain** → введи `aizakaz.com`

Подожди 5-30 минут на DNS propagation.

## Бонус: SSL

Glitch выдаёт **бесплатный SSL** автоматически через Let's Encrypt. Сайт будет работать по `https://`.

---

## 🎯 Готово

После всех шагов:
- ✅ Код в GitHub
- ✅ Хостинг на Glitch (бесплатно)
- ✅ Токен спрятан в `.env`
- ✅ Свой домен типа `aizakaz.com`
- ✅ HTTPS из коробки
- ✅ Заявки летят в твой Telegram-бот
