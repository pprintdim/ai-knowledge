# geo-pilot — стан

## 2026-11-30
- Етап 1 зроблено: тека проєкту, git (гілка main), міграція `20261130000000_init.sql` (profiles, subscriptions, sites, site_credentials, audits, pages_geo, mention_queries, mention_checks, jobs + RLS, ліміт сайтів тригером, claim_jobs), `.env.example`.
- Міграцію й RLS перевірено на PGlite (зі стабом auth.*), на справжньому Supabase ще не запускалась.
- Локально: Docker встановлений, але демон не запущений; supabase CLI нема (ставити через npx).
- Відкриті питання до Етапу 2: локальна БД (Supabase CLI в Docker чи хмарний проєкт); inject.js не бачать AI-боти без JS — потрібен серверний шлях доставки JSON-LD; прихований FAQ-блок із розбору Gemini не робимо (клоакінг).

## 2026-11-30 — Етап 2
- Локальна інфраструктура: Colima (COLIMA_HOME на SSD `/Volumes/Projects/_tools/colima`, 2 CPU / 4 ГБ) + Supabase CLI як devDependency. Запуск: `colima start`, далі `npm run db:start` (без realtime/storage/logflare тощо). Studio — http://127.0.0.1:54323.
- Env: `.env` немає; `scripts/with-env.mjs` читає секцію `## geo-pilot — env` з ACCESS-SERVERS.md. `npm run dev|build|scan` ідуть через нього, `npm test` — ні (тести чисті, БД не чіпають).
- Next.js 16.4: `middleware` тепер `proxy.ts`; з `cacheComponents` у роутах не можна `export const runtime`. Перед правками читати `node_modules/next/dist/docs/`.
- Сканер: `src/lib/geo/` (fetcher із SSRF-захистом, robots, extract, score, scanner), `POST /api/audit`. Ходить лише під власним UA, сторінки товарів — по одній з паузою, на 429 один повтор і стоп.
- Shopify: 429 на сторінки товарів давали ПАЧКИ паралельних запитів (і мої повторні тести з одного IP); послідовний режим магазини пропускають (2026-12-01 deathwishcoffee.com: 5 сторінок, 76/100, 6,6 с). Якщо все ж 429 — один повтор, стоп, і добір товарів з публічного `/products.json` (лише якщо robots.txt дозволяє). У фіді немає JSON-LD → `score.schema = null`, `partial = true`, total рахується від виміряних критеріїв. Обходити ліміт підміною UA НЕ можна.
- WooCommerce сканується повністю (porterandyork.com: 40/100, 5 товарів, ~5–9 с). demo.opencart.com за Cloudflare-челенджем — 403, повертаємо `refused`.
- Проби фаєрволу шлють запит на головну з UA GPTBot/OAI-SearchBot/PerplexityBot/ClaudeBot — рішення лишити чи прибрати за користувачем.

## 2026-12-01 — Етап 3 (коміт e9f59d6)
- Схема БД без змін (міграцій нема). Edge Runtime у Next 16 застарів → `/api/v1/inject.js` працює на Node, швидкість дає CDN-кеш (`s-maxage=3600, swr=86400`; для «нічого немає» — 300 с).
- inject.js двокроковий: `?siteId=KEY` → завантажувач (один на магазин), який підключає `?siteId=KEY&url=<адреса сторінки>` → JSON-LD + answer-блок. Видимий блок ставиться лише в контейнер `[data-geo-pilot-answer]`. Пошук сторінки — за md5 нормалізованої адреси, з варіантами www/без і http/https.
- Генератор сторінки (`schema-generator.ts`): факти (ціна, наявність, артикул, рейтинг) — лише з даних магазину; модель пише summary / best_for / key_facts / FAQ. Пункти з числами, яких нема в джерелі, відкидаються. Offer без підтвердженої наявності не публікується. Якщо на сторінці вже є Product із ціною — додаємо лише FAQPage (не дублюємо). Усе проходить `validateGraph`.
- llms.txt/llms-full.txt (`llms-generator.ts`): структуру збирає код, модель пише лише опис магазину; без ключа — детермінований опис.
- Черга: `src/lib/jobs/` (store-інтерфейс + Supabase-реалізація, handlers, worker), роут `GET|POST /api/jobs/run` з `Authorization: Bearer CRON_SECRET`. Задачі: crawl_catalog → generate_page ×N → generate_llms. Ліміт товарів тарифу тримає воркер у crawl_catalog. 429 від магазину чи LLM → задача відкладається без витрати спроби.
- Shopify-каталог береться з `/products.json` (сторінки не обходимо); валюти у фіді нема → без `sites.currency` offers не буде.
- CLI без бази: `npm run generate -- <url товару> [--currency USD] [--lang en]`.
- НЕ перевірено наживо: виклик OpenAI (ключ порожній) і воркер на справжньому Supabase (Colima зупинена; логіка покрита тестами зі сховищем у пам'яті). Перевірено: 34 тести, typecheck, eslint, build, заголовки роутів на `next start`.
- Не зроблено (на Етап 4): запуск обходу з UI (створення сайту + enqueue crawl_catalog), роздача llms.txt магазину, структуровані MerchantReturnPolicy/shippingDetails (потрібні поля країни/днів у профілі сайту), пониження тарифу (вимкнення зайвих сторінок), серверна доставка JSON-LD для ботів без JS.

## 2026-12-03 — Етап 4 (коміт 6a09de3)
- UI: shadcn/ui стиль `base-nova` (Base UI, без `asChild` — на `<Link>` ставити `buttonVariants()`), лише світла тема, токени в `globals.css` (signal `#2b50e0`, crit/warn/ok), фірмовий елемент — шкала з 25 поділок на критерій (`score-strip.tsx`). Мова інтерфейсу — англійська.
- Сторінки: `/` (лендінг + безкоштовний аудит), `/audit/[id]` (публічний звіт, noindex, CTA «Fix it in 1 click» → `/dashboard?add=<домен>`), `/login` (код із листа), `/auth/confirm` (вхід за посиланням), `/dashboard` (магазини, ліміт тарифу), `/dashboard/sites/[id]` (вкладки `?tab=` overview/products/llms/settings), `…/products/[pageId]`, `/dashboard/billing`.
- Серверні дії — `src/app/dashboard/actions.ts`: спершу перевірка власника користувацьким клієнтом (RLS), далі запис/черга через service_role.
- Lemon Squeezy: `src/lib/billing/lemonsqueezy.ts` + `/api/webhooks/lemonsqueezy` (HMAC-SHA256 сирого тіла, `custom.user_id`); понад ліміт магазинів — зайві ставляться на паузу. Тарифи — `src/lib/plans.ts`. Ключів нема → у кабінеті «Billing is not connected yet».
- `/api/v1/llms.txt?siteId=KEY[&full=1][&download=1]` — для магазинів, що не можуть покласти файл у корінь (редірект).
- Локальна черга: `npm run jobs` (опитує `/api/jobs/run`).
- cacheComponents: у `requireUser()` першим іде `await connection()`, інакше «Date.now() while prerendering».
- Граблі: Colima не монтує `/Volumes/Projects`, тому свій шаблон листа (`supabase/templates/otp.html`, блок `template` у `config.jsonc`) локально не підхоплюється — Docker бачить порожню теку, і лист приходить без 6-значного коду. Потрібен mount теки проєкту в Colima (рішення за користувачем); тимчасово — вхід за посиланням із листа в Mailpit (:54324).
- Адаптив 375px перевірено скриптом: тексту <12px нема, тап-таргети ≥36px; `flex-1` у колонці стискав поле до 30px → `w-full sm:flex-1`.
- Перевірено наживо: аудит → звіт → вхід → додавання магазину → crawl_catalog на справжньому Supabase (10 сторінок = ліміт free), вкладки кабінету, збереження профілю, build, 40 тестів.
- НЕ перевірено: введення 6-значного коду, генерація OpenAI (ключ порожній → generate_page падають «LLM API key is not configured»), чекаут і вебхук Lemon Squeezy на справжніх ключах.
- У локальній БД лишились тестові дані: користувач owner@geo-pilot.test, магазин porterandyork.com, аудити, задачі.

## 2026-12-03 — генерація на Claude API
- OpenAI прибрано: `src/lib/llm/claude.ts` (`createClaude`, офіційний `@anthropic-ai/sdk`, структурована відповідь через `output_config.format` з JSON Schema, без temperature — нові моделі його не приймають). Env: `ANTHROPIC_API_KEY`, `CLAUDE_MODEL_BULK` (типово `claude-haiku-5-5`, тексти товарів), `CLAUDE_MODEL_SMART` (типово `claude-opus-5-5`, опис магазину для llms.txt; для нього ввімкнено серверний fallback на відмову).
- Ключ `ANTHROPIC_API_KEY` у секції `## geo-pilot — env` вписав користувач (копіювати ключ з іншого проєкту мені класифікатор не дає).
- Перевірено наживо (porterandyork.com): черга на справжньому Supabase → 10/10 товарів на `claude-haiku-5-5` (~2,2k токенів на вхід / ~0,7k на вихід на товар), llms.txt на `claude-opus-5-5`, `inject.js` віддає JSON-LD сторінки.
- Граблі: JSON Schema не виражає довжин, тож модель інколи дає пункт довший за ліміт zod — тепер такий пункт відкидається окремо (`fitting()` у `schema-generator.ts`), а не валить усю сторінку; ліміти прописані в промпті.
- Граблі Colima: після `colima stop --force` лишається осиротілий `ssh … ssh.sock [mux]` (ppid 1), який тримає порти 54321–54324 → з хоста таймаут, усередині VM усе 200. Лікується `kill` цього процесу + `colima stop` + `colima start` + `npm run db:start`.
- Якість, не зроблено: назва товару береться з title сторінки разом із SEO-хвостом («… | Porter & York»); формулювання «the product page says» у відповідях.
