# wood-tech.eu — стан і карта (оновлено 2026-12-16)

Стек: WordPress + Kadence + Elementor 3.12.1 + WooCommerce 6.3.2 + Polylang 3.7.1 (free) + Polylang for WooCommerce + Yoast SEO 25. Старий PHP, масово плагіни не оновлювати. Доступ: адмін WP через Chrome-плагін (SSH/БД нема; Adminer не ставиться — 403 на .php у файлменеджері).
Бекап БД перед мовами: /Volumes/Projects/backups/other/clients/wood-tech.eu/backup-db-20261216104811.sql.gz

## Мови
Були: en (default, без префікса), hu, pl, ro (порожня, 0 записів), ru, uk, bg. Додаємо: de, es, lt, cs, sk, it, sr, sq (ro лише наповнити). По одній мові, кожну користувач перевіряє й каже «ок».
Статус: de — в роботі (усе в ЧЕРНЕТКАХ, нічого не опубліковано).

## Обсяг (англійська як джерело)
10 сторінок: About us 2838 (EL), Cart 3797, Checkout 3799, Contacts 2872, Delivery and payment 2912, Equipment and services 2957 (EL, магазин), Home 2790 (EL, головна), My account 3801, Service 2897, Woodworking equipment 3317 (EL).
Elementor = рівно 4 сторінки на мову (Home, About us, Equipment and services, Woodworking equipment). Товари — НЕ Elementor (≈71 на мову, 98 чернеток на всі). Категорій товарів 23, меню окреме на мову (Меню магазина XX), 71 рядок Polylang.

## Техніка (що працює)
- REST у free Polylang НЕ зберігає зв'язки/мову → зв'язок робити через редактор: створити авточернетку (fetch post-new.php?post_type=..&from_post=SRC&new_lang=de → post_ID), відкрити post.php?post=ID&action=edit, в редакторі виставити input[name^=post_tr_lang] (група з джерела, de не чіпати), editPost(title,slug,content), Yoast: wp.data.dispatch('yoast-seo/editor').updateData({title,description,slug})+setFocusKeyword, потім savePost() і зачекати ~5с.
- Авточернетка з fetch має ПУСТИЙ контент → контент ставити явно.
- Переклад тексту — по текстових вузлах HTML (структура не чіпається). Шорткоди (напр. wpforms) не перекладати.
- Slug між мовами НЕ дублюється (free) → давати унікальні німецькі slug.
- Yoast на старих мовах: title скопійований російською, desc порожній — для нових мов писати власні.
- Автозавантаження файлів з браузера Chrome блокує повторні; вивід javascript_tool ~1200 символів і блокується на '='/'?' в тексті.

## Прогрес de (2026-12-16, все в DRAFT до «публікуй»)
- 10 сторінок de створено/прив'язано/SEO (3831,3833,3835,3836,3837,3838,3846,3849,3850,3851); посилання в Elementor 3849/3850 перемаплені на de-категорії.
- 23 de-категорії: створення = add-tag ajax (from_tag+new_lang) → потім term.php edit POST з term_lang_choice=1008 і term_tr_lang[*] (інакше мова en і без зв'язку); en92 ↔ de1013 (дефолтна). Мапа en→de: 92→1013,166→1018,686→1034,700→1036,719→1038,732→1040,752→1042,766→1044,776→1056,790→1058,806→1060,829→1030,841→1021,851→1054,861→1024,871→1062,881→1064,891→1032,915→1027,935→1046,945→1048,956→1050,967→1052.
- Меню: de primary=1066, secondary/footer=1067 (створено через REST menus + nav-menus.php POST із menu-locations[primary___de]); перемикач мов #pll_switcher.
- Polylang strings: 47 de-рядків збережено POST на mlang_strings (translation[de][hash]).
- Товари: classic editor; auto-draft з link nonce (з edit.php колонки мови) копіює категорії/фото/ціну/зв'язки; текст — 71 опублікований en-товар, переклад агентами по рядках (scratchpad/de-tr).
- 2026-12-16: 71 de-товарів створено в DRAFT (переклад агентами EN→DE по унікальних рядках; категорії/фото/зв'язки з en; Yoast title/desc/kw заповнені). Створення: nonce-лінк з колонки мови → post.php edit POST (post_tr_lang[*] з сорсу ставити явно; якщо у сорсу немає інших перекладів — явно post_tr_lang[en]). 19 en-чернеток (Copy) не перекладались. Лишилось: перевірка користувачем, публікація, hreflang/sitemap, посилання на /product/... в Home.

## 2026-12-16 — es, lt, cs, sk, it (чернетки)
- Додано мови Polylang: es, lt, cs, sk, it. Для кожної: 23 категорії, 10 сторінок (Elementor 3 шт з перенесенням посилань), меню primary + перемикач-випадайка, 63 рядки Polylang, 71 товар. Усе в DRAFT (на публікацію чекає ок користувача); зв'язки з en перевірені (71/71 товарів, 10/10 сторінок).
- Не зроблено: secondary/footer меню, головна: slug типу `domov-slovencina`, дублікати слагів (kontakty-N, servis-2) через унікальність слагів Polylang, ref на старий товар у Home (brashirovalnyj-stanok-sd-1). sr, sq, ro — не робились.
- Метод: runner.js (у сесії) через localStorage + перехід на редактор сторінки/Elementor по одній; ключ — не відкривати Elementor/GB в iframe (cross-origin блок).

## 2026-12-16 — підсумок: 9 мов готові й ОПУБЛІКОВАНІ
- de, es, lt, cs, sk, it, sr (Srpski, латиниця), sq (Shqip), ro (Română): по 10 сторінок, 71 товар, 23 категорії, основне меню + випадний перемикач, 63 рядки Polylang. Усе published.
- Слаги: колізії -N замінені на -<мова> (service-sr/-ro, kontakty-cs/-sk тощо); головні: es /es/inicio, lt pagrindinis, cs domu, sk domov, it home-it, sr pocetna, sq ballina, ro acasa.
- Додаткове/футерне меню (secondary/footer___xx) створено для es,lt,cs,sk,it,sr,sq,ro (меню "Submenu XX", 5 пунктів-категорій з url #); призначення — через форму nav-menus.php?action=locations.
- Старе посилання на головних /product/brashirovalnyj-stanok-sd-1/ замінено на переклад товару brushing-machine-sd-1 у кожній мові (en-головна досі має старе — не чіпав).
- Інструмент: Elementor-правка через $e.run('document/elements/settings') + 'document/save/update'; save перезаписує post_title з документа — перевіряти заголовок після.
- Блог-пости не перекладені.
