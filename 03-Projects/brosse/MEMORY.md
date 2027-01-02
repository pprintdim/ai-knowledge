# brosse — стан

## 2026-12-31 — Google Ads API доступ, OAuth у Production
- Рівень доступу Ads API — у GCP-проєкті OAuth-клієнта (developer token з 2026-09 не діє): Cloud console → `google/ads-apis/overview?project=civil-tube-517411-d9` (номер 870109341593). Зараз **Explorer**; Basic — «Apply for access» там же, бренд верифіковано, ще не подано.
- 2SV на info.brosse@gmail.com увімкнено (passkey).
- Google Auth Platform: застосунок «Brosse» у **Production**, бренд верифіковано (лого, домен brosse.com.ua, головна/polityka-konfidentsiynosti/umovy).
- Refresh token у `secrets/google-brosse-oauth.json` перевидано 2026-12-31 (12/12 скоупів, invalid_grant закрито); у Chrome акаунт — authuser=2.

## 2026-12-30 — умови = чекаут, адреса
- БД (бекап backups/…/brosse.com.ua/backup-db-*-terms-address.sql): «Доставка і оплата» (info 6, uk/ru/en) — прибрано блоки «Самовивіз» і «Банківський переказ», мета без самовивозу; «Публічна оферта» (info 5) — лише накладений платіж і НП, адреса «02000, … Гніздовського, 15» (було 02094 … 15-Д); FAQ головної (`module_home_faq_content` item 8, 3 мови); `brosse_address` → 02000 … 15. «Обмін і повернення» не чіпали (повернення коштів на рахунок — коректно).
- Design doc для Basic Ads API: `materials/…/care/brosse.com.ua/google/brosse-ads-api-design-basic.pdf` (MCC 990-404-1817). OAuth brosse теж invalid_grant з 2026-12-30.

## 2026-12-13 (3) — AI-пошук, запуск Merchant/індексації (коміт 4273f1f)
- `llms.txt` у корені, IndexNow-ключ `59d7fcfc91fd3c292021c062f31ccd18.txt` (подано 29 URL, 202). robots.txt закомічено бойовою версією (= robots-live.txt): блок «пускаємо всіх AI» прибрано — він ще й знімав для GPTBot/ClaudeBot заборони кошика/акаунта; тепер закриті лише GPTBot/CCBot/Bytespider, AI-пошук іде під `*`.
- Merchant 5932635215: free-listings ENABLED, 6 товарів «Pending initial review», issues нема. GSC: sitemap перенадіслано 12-13 (8 warnings від старих обходів).
- Відкрите (БД, чекає «ок»): «Доставка і оплата», «Умови», FAQ-блок (головна/про нас/товар) ще обіцяють самовивіз у Києві й банківський переказ, а в чекауті лише НП + накладений платіж; в умовах адреса «02094 … 15-Д» проти 02000 у Merchant.

## 2026-12-13 (2) — Merchant, фід, чекаут (коміти f9f0061, 261efd9)
- 2026-12-13 чистка (коміт 14c1c02): те саме, що в realchem (стокові модулі, Google Shopping, flat, klarna_fee, fraud); БД — DROP oc_googleshopping_*. Бекапи в backups/…/brosse.com.ua/.
- Merchant 5932635215 (info.brosse): адреса вул. Якова Гніздовського, 15, Київ, 02000, підтримка +380731081212 / brosseinfo@mail.com; доставка НП 1–2+1–3 дні, 60 ₴, безкоштовно від 4000 ₴; повернення 14 днів. GCP 870109341593 зареєстрований у Merchant API. Data source 10804196231 (фід uk, щодня 07:00 Київ, лише FREE_LISTINGS) — 6/6 товарів. Зв'язка з Ads — productLinks (Ads API), бо services:propose дає precondition failed.
- Фід google_base портовано з realchem; правка: мова з registry language_code, config_language не чіпати (від неї префікс /ru/). Категорія Google 1874. Крон root `# brosse-feed`.
- Чекаут: валідатор як у групі (system/library/formguard.php, phone.php), БД: лише cod + НП (відділення/поштомат/курʼєр НП); free від 4000 ₴ лишено.
- robots.txt у робочій теці має ЧУЖІ незакомічені зміни — не комітити/не деплоїти без власника.

## 2026-12-13 — Google: GA4 + Ads + кампанія (коміт fe46817 у main)
- Акаунт info.brosse@gmail.com; OAuth — secrets/google-brosse-oauth.json (GCP brosse-oauth = civil-tube-517411-d9 / 870109341593, Testing — краще Publish app, бо refresh протухає за 7 днів). ACCESS-NCG «Google — brosse»: BROSSE_ADS_DEVELOPER_TOKEN/CUSTOMER_ID/MCC_ID, GTM-N227266T (це тег Google від Ads, не контейнер GTM).
- Ads: Brosse 878-905-9031 (UAH), MCC 990-404-1817. AW-18631516395, «Покупка (brosse.com.ua)» label Lm0kCMzHxcsdEOvBmbRF основна; GA4 generate_lead основна, GA4 purchase другорядна. Кампанія «Brosse — Пошук | Щітки» id 24633183829 PAUSED, 200 ₴/день, CPC≤15 ₴, 6 груп.
- GA4: account 420255861, property 569512981, потік G-8WMKVBHLVM, зв'язаний з Ads. На сайті GA4 іде через «Дизайн → Скрипти та аналітика» (module_scripts_ga4, статус увімкнено); стокові analytics/* шапка навмисно не виводить. analytics_google_code теж = G-… (з нього advertise бере ID для purchase у GA4).
- Код: стоковий Google Shopping (advertise/google) замінено легким gtag-модулем з realchem (адмінка uk/en/ru), 8 подій advertise_google; generate_lead з «купити в 1 клік» і контактів. БД бекап backups/…/brosse.com.ua/backup-db-20261213113605.sql.
- Відкрите: Merchant Center + фід google_base (лише Merchant, як realchem); Search Console: /ru/ в індексі, решта чекає переобходу.

## 2026-10-13 — нульовий етап посадки ЗРОБЛЕНО
- Макети PSD → `materials/Jpg/{1920,mob}` (sips; ImageMagick ці PSD не читає).
- DNS-зона Hetzner (id 1642648): @, www, html → 46.224.100.254. Сайти в CloudPanel: `brosse.com.ua` (user `brosse`, PHP 8.3) і `html.brosse.com.ua` (user `htmlbrossecomua`), LE-сертифікати, замок `site-auth` на обох (логін brosse, пароль в ACCESS.md).
- **Верстка**: гілка `html` (від `lovable`) — TanStack Start з `prerender` у vite.config.ts, 7 роутів у свої `index.html`; Lovable-асети (`/__l5e/assets-v1/...`, 30 МБ: відео, PNG щіток, шрифт) скачано й покладено в `public/`. Збірка `npm install && npm run build` → `.output/public`, деплой `brosse-html-deploy.sh sync --full`. Локально гілка живе у worktree `html/` (гітігнорований у main). robots на сабдомені — Disallow all.
- **OpenCart**: `main` — orphan з чистого 3.0.3.9 + стартовий набір (brevo, дропдаун «Кеш», медіатека hydro-*, постери/мобільні відео, theme_settings), гейт `config_noindex` (meta + X-Robots-Tag, увімкнено), фікс втрати ключів при збереженні налаштувань, мови uk-ua (дефолт, пакет з autochemicals ери 3.0.3.1 — окремі ключі можуть бути сирі) + en-gb, валюта UAH, тема `brosse` = копія default (`config_theme=default`, `theme_default_directory=brosse`), лого `image/catalog/logo.svg` з верстки, стокові платіжки/доставки/фіди/демо вичищені. `install/` знято, `db.php` лише на сервері (gitignored), storage `/home/brosse/storage/` (vendor там же). Vhost домену з OpenCart-rewrite, `/system`, `/storage`, controller-теки — 403.
- Адмінка `https://brosse.com.ua/admin/` (admin / ACCESS.md) — дашборд, налаштування, товари, мови, медіатека відкриваються без нотісів.
- Граблі: у деплой-скрипті виключення треба якорити (`/db.php`), інакше rsync зрізав `system/library/db.php` і cli_install падав з «Class DB not found».
- Lovable-репо: гілка `lovable` ЛИШИЛАСЬ джерелом; `main` force-push-нуто під OpenCart — якщо Lovable був підключений до `main`, синк треба перевести на `lovable`.
- Далі: порт верстки в тему `brosse` (hero/секції → модулі), товари/набори, мінімум натяжки (маска телефону, один клік, OTP-попап, ajax-пошук, тости), Brevo-ключ у `config_mail_parameter`.
## 2026-10-14…17 — верстка догнана до lovable
- /product: картка з відео фіксована 10:11 (≤340px), у картці й галереї — оригінал розпаковки `brosse.mp4` (320×568, кращого нема), `brush-spin` прибрано.
- Злито lovable: нові інтро/hero-відео (intro-block, hero-boot/coat/block-care; старі intro/hero-man прибрано), потім кабінет на Supabase (`.env` з publishable-ключем у репо): сторінки /auth /account /cart /wishlist /viewed /forgot-password /reset-password /404 додано в STATIC_ROUTES — усього 15 пререндерених. Після мержу з lovable завжди `npm install` (нові deps) і докачати нові `__l5e`-асети з `https://879ed7b9-f37f-4ea4-80da-0baad12c504a.lovableproject.com`.
- Замки site-auth зняті з обох сайтів на прохання користувача; індексацію тримає config_noindex / robots.
## 2026-10-17 — старт натяжки (рішення користувача: 5 товарів-щіток, за основу варіант із лендингом)
- Локальна БД `brosse` у MAMP MySQL (root/root, порт 8889) з дампу проду `backups/backup-db-20261017205822.sql`; локальний `db.php` (gitignored); сайт `http://localhost:8888/brosse/`. Підтверджено користувачем: сідер (категорія «Щітки» + 5 товарів BR-01…05, ключ `brosse_shop_category_id`, контакти в config) — спершу локально, потім на прод; лейаути модулів — окремим кроком.
- `reset-password` у OC не буде (OTP без паролів) — хвіст Supabase-варіанту в lovable.
- Паралельно запущено: Fable — фундамент теми (brosse.css з Tailwind-збірки, brosse.js, header/footer/home, мінікошик `common/cart`, OTP `common/user_popup`, `common/quick_order`, intl-tel-input, тости) + контракти `THEME-CONTRACTS.md`; агент-сідер (`scratchpad/seed/seed-brosse-catalog.php`); 2 агенти специфікацій → `03-Projects/brosse/specs/` (home_* секції і page_* сторінки). Далі: `oc-module-builder` на home_* модулі, `layout-porter` на сторінки (product, checkout, about, contact, account, success/error/404), `page-auditor` перед здачею, `seo-filler`, `oc-launch`.
- Мережа на машині сьогодні падала кілька разів (ENOTFOUND/Network unreachable) — агенти можуть відвалюватись по API, перезапускати.
- Сідер виконано локально і на проді (ідентичні id): категорія «Щітки» id=1 (seo `shchitky`/`brushes`), товари 1–5 = BR-01 Premium 899 / BR-02 Suede 599 / BR-03 Sole 499 / BR-04 Classic 699 / BR-05 Dauber 399, картинки `image/catalog/products/brosse-*.png`, seo `brosse-<slug>`; `brosse_shop_category_id=1`, `config_telephone/config_address`, `brosse_public_email/brosse_address` (код `brosse`). Додано uk-ua рядки `oc_stock_status`. Копія скрипта — `backups/seed-brosse-catalog-20261017.php`. Відкрите: у cart.ts фото premium/sole переплутані з гравіюванням (premium → синтетика, sole → креп) — уточнити в клієнта; `brush-horse.png` ні до чого не привʼязано.
## 2026-10-18 — порт сторінок (стан на ранок)
- Коміти в main: фундамент `144df12`, модулі головної `d6ded4d`, кабінет `3e6d514`, товар+каталог `aa1844a`, about/contact/404 `a05ffc3`, action.php `221c493`. Локально виконано `scripts/home-layout.php` і `scripts/about-page.php` (лейаут Home з 7 модулями; лейаут About з home_video+home_faq у content_bottom). Локальний `.htaccess` (RewriteBase /brosse/, gitignored) для ЧПУ на MAMP.
- Вночі ноут засинав: порт-агенти падали; чекаут-агент на Fable вперся в **ліміт кредитів Fable** — далі субагенти лише на дефолтній моделі. Чекаут перезапущено (у роботі). Специфікації сторінок (page_*) так і не написані — порти йшли з HTML/TSX напряму.
- **Прод: 500 на головній** після обірваного деплою (rsync пройшов частково/повністю, скрипт лейаута на проді не запускався; SSH на сервер відбиває — fail2ban після нічних обривів). Треба: дочекатись SSH → `brosse-deploy.sh sync` → `php8.3 scripts/home-layout.php` і `about-page.php` на проді → логи → перевірка.
- Паралельно запущено: вкладка «Brosse» у Налаштуваннях (ключі brosse_*, config_instagram/telegram), seo-filler (аліаси /about /contact /checkout /account через startup/seo_url.php + мета), page-auditor по готових сторінках.
- Відкрите: `brosse_free_shipping_from`/`brosse_delivery_from`/`brosse_public_email` поки без значень у проді (сідер дав public_email/address); атрибут «Відео» для товару не заведений (без нього немає відео-слайда); формат ціни `899.00 ₴` (верстка без копійок — подумати про decimal_place 0 для UAH); тост після logout не показується (footer не читає session success).
## 2026-10-18 (день) — натяжка задеплоєна на прод
- Прод https://brosse.com.ua: головна (7 модулів), /shchitky, /brosse-*, /about, /contact, /checkout, кабінет, 404 — усе 200; скрипти посадки виконано на проді (home-layout, about-page, seo-brosse, product-media, checkout-setup.sql; UAH без копійок). `main` запушено на GitHub.
- **Доступ до сервера**: публічні 22/8443 відбивають для всіх (і через VPN), хоча сервер сам пускає, ufw/fail2ban чисті — блок десь перед сервером. Робочий шлях — Tailscale: сервер = `bybit-srv` 100.64.35.62; усі скрипти (`hetzner-ssh.sh`, `brosse-deploy.sh`, `brosse-html-deploy.sh`) приймають `HETZNER_HOST=root@100.64.35.62`.
- Чекаут: одна сторінка `checkout/checkout` (+`summary`, `confirm`), success/failure на `common/success.twig`, стокові кроки → 301; `mail/order.php` обгорнутий try/catch (інакше помилка Brevo лишала замовлення зі статусом 0). НП — текстові поля міста/відділення (готового пікера в групі нема); flat = «Нова Пошта» 60 ₴, free від 4000, pickup; оплати cod/bank_transfer (реквізити — заглушка в адмінці).
- Правило користувача (записано в глобальний CLAUDE.md): після натяжки зміни з `lovable` тягнемо і у верстку (сабдомен), і в OpenCart. Перший такий синк — два нові hero-слайди (3D-коробка, презентація набору; mp4+webm+постери+тривалість): верстка залита, порт у `home_hero` у роботі (поля webm/poster/duration, `scripts/hero-slides.php`).
- Відкрите для клієнта/запуску: ключ Brevo для owner@brosse.com.ua (`config_mail_parameter`) — без нього OTP і форми не шлють листи; реквізити bank_transfer; реальні тексти home_text/stats/faq, характеристики товарів; фото premium/sole vs гравіювання; sitemap.xml нема (фіди знято) — зробити контролер перед запуском; `config_noindex=1` і robots Disallow лишаються до запуску (`robots-live.txt` готовий).
- Синк hero з lovable завершено на обох рівнях: сабдомен (коміт `44408aa` в html) і OpenCart (`2dbb501` в main, `scripts/hero-slides.php` виконано локально й на проді: 5 слайдів, webm, тривалості 6500/6500/6500/25000/20000). Відео в `image/catalog/video/` на проді (поза git — rsync з робочого дерева).
## 2026-10-18 (вечір)
- Вітальний тизер = порт hydrophob.net 1:1 (`common/welcome`, `BrosseWelcome`, кука `brosse_welcome`, адмінка Дизайн → Вітальний тизер), без «пропустити»; відео brosse-box-3d (contain); звірено кадрами з живим hydrophob.
- Анімований лого з lovable — партіал `common/logo` (`draw` для тизера), CSS `brosse-logo.css`.
- Кукі-банер як hydrophob (`brosse_cookie_consent`, Consent Mode v2 у head), сторінка політики `polityka-konfidentsiynosti` (info id 3).
- Попапи: фікс подвійного translate (Tailwind v4 `translate` + transform) і `.tap{position:relative}` → клас `.brosse-close`.
- Валюти: UAH/USD(1/41.5)/EUR(1/45), `scripts/currencies.php`, перемикач у шапці.
- Мови: uk-ua (дефолт), ru-ru (id 3 локально; `scripts/lang-ru.php`, слаги ru: shchetki, politika-konfidentsialnosti), en-gb вимкнена. Нові тексти теми — ключі в усіх трьох мовах.
- Усе застосовано і на проді.
- 2026-10-18: ключ Brevo (owner@brosse.com.ua) в config_mail_parameter локально і на проді (ACCESS.md); тест листа з контактної форми на проді пройшов без помилки. Ключ без прав на ресурс account — перевірити верифікацію домену в кабінеті Brevo не можна з API.
## 2026-10-18 — тексти магазину (scripts/content-fill.php, ще НЕ застосовано)
- `scripts/content-fill.php <ROOT> --dry-run|--apply` (після lang-ru.php): мета магазину + `brosse_home_meta` (мета головної по мовах, читає common/home.php), home_text/stats/faq(11)/video/brushes/hero-тексти, about_page, описи 5 товарів (структура картки), атрибути «Жорсткість»/«Призначення», опис категорії (структура: навіщо → як обрати → помилки), інфо-сторінки 6/4/5/3 → «Доставка і оплата» / «Обмін і повернення» / «Публічна оферта» / політика (слаги uk/ru), config_checkout_id=оферта. Lorem прибрано й з дефолтів home.php.
- uk-ua мовний пакет: 460 англ. рядків перекладено; shipping flat/free/pickup = Нова Пошта/Безкоштовна/Самовивіз (uk/ru/en).
- Клієнт має підтвердити: жорсткість щіток, ворс Suede/Dauber (атрибут «Ворс» з product-specs — з верстки), графік Пн–Пт 9–18, опт від 5 шт, юр. особа продавця для оферти/політики, IBAN (bank_transfer зараз — «реквізити надішле менеджер»).
- 2026-10-18: вітальний — brosse-box-3d-smooth.mp4 (60 fps, з lovable) + постер з нього; у CloudPanel «Гілки» вузлу Brosse (id c47ab72e2203) додано домен brosse.com.ua (бекап structure.json у /root/branches-structure.json.bak-*).
## 2026-10-18 (ніч) — посадка доведена
- Мови: URL-префікс `/ru/` (uk без префікса), перемикачі — посилання з hreflang (шапка, підвал, мобільне меню), модулі читають `registry language_code` (раніше брали дефолт `config_language` → ru показував uk). Sitemap `/sitemap.xml` (feed google_sitemap + XSL), robots-live з Sitemap.
- Суми в текстах — токени `{uah:N}` (подія `event/money`, `BrosseMoney`), конвертуються за валютою; скрипт `scripts/money-tokens.php`.
- Чекаут за стандартом групи (delivery-движок, довідник НП `oc_np_warehouse` 55k, WayForPay чекає реквізитів), адмінка як hydrophob (заявки `oc_lead`, SEO-мета, скрипти/аналітика, меню сайту).
- Скрипти на проді виконано: checkout-standard, np-warehouses-sync, admin-parity, launch-setup (+ видалено лейаути Manufacturer/Affiliate/Compare, дампи — `backups/prod/`), money-tokens. nginx: `/db.php`, `/config.php` → 403.
- «Розроблено: pprintdim.com» у підвалі сайту й адмінки; кнопка «У кошик» → «Додано ✓» на 2.5 с.
- До запуску: `config_noindex=1`, robots Disallow — знімаємо за командою; Search Console + sitemap.
- 2026-10-19: листи не йшли — Brevo відхиляв відправника owner@brosse.com.ua (домен не автентифікований). У Hetzner DNS додано: @ TXT SPF include:spf.brevo.com + brevo-code (спільний код акаунта, як у realchem/hydrophob), brevo1/brevo2._domainkey CNAME → b1/b2.brosse-com-ua.dkim.brevo.com, _dmarc p=none. Ключ API без прав «account» — домен у Brevo треба додати й автентифікувати вручну в кабінеті.
- 2026-11-25: Tailscale прибрано (сервер вийшов з tailnet) — `HETZNER_HOST=root@100.64.35.62` більше не працює, лише публічний IP.
