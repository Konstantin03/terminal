# Аудит https://sferaauto24.ru

Повторная проверка: **16 августа 2026** (после доработок). Первичный осмотр: 13 августа 2026.

Объект: продакшен-сайт, не исходники репозитория `Konstantin03/terminal`.

Стек без смены: Flutter Web (`uclient_app` 1.0.0), CanvasKit, Firebase (`uclieant-app`), nginx, Let’s Encrypt, PWA.

Проверено снаружи теми же методами: заголовки, TLS, пути, Lighthouse mobile, неавторизованное чтение Firestore, размеры ассетов. Запись в базу не делалась.

---

## Краткий итог сейчас (16.08)

Большая часть критичных замечаний закрыта: `providers` больше не читается анонимом, стоят HSTS/CSP/XFO, www уходит на apex, трафик на телефоне упал примерно с **10 МБ до 4.3 МБ**, TTI с **24 с до 18 с**. Accessibility **1.00**.

Остаётся тяжёлый CanvasKit на CPU телефона и слишком строгий CSP (режет Roboto и `apis.google.com` — это бьёт по Firebase Auth).

| Область | 13.08 | 16.08 | Комментарий |
|---|---|---|---|
| Безопасность | Слабо | Лучше | `providers` закрыт; витрина в `provider_public`; заголовки есть |
| Скорость | Слабо | Средне | ~4.3 МБ вместо ~10 МБ; TTI всё ещё ~18 с |
| SEO | Хорошо | Хорошо | www убран из sitemap |
| Адаптив / a11y | Смешанно | Хорошо | зум чинят скриптом; `orientation: any` |
| PWA | Слабо | Слабо | SW по-прежнему сам снимается |

---

## Что изменилось после доработок

| Пункт прошлого аудита | Было | Стало |
|---|---|---|
| Firestore `providers` целиком публичен | Аноним читал телефон, email, ИНН, ОГРН, `ownerUid`, подписку | **403** на список и на старый id документа |
| Публичная витрина | Не было | Коллекция **`provider_public`**: имя, адрес, координаты, часы, фото, услуги, **телефон**. Нет email/ИНН/владельца/подписки |
| HSTS / CSP / X-Frame / Referrer / Permissions | Не было | Есть. `server` без версии. `X-Frame-Options: DENY`, `frame-ancestors 'none'` |
| www vs apex | Оба 200, www не в Auth | **301 www → apex**; `www.sferaauto24.ru` добавлен в authorized domains |
| Catch-all 200 на `.env`, `.map` | HTML 200 | **404** для путей с расширениями; маршруты `/login` по-прежнему HTML |
| WASM без сжатия | chromium ~5.8 МБ | gzip **~2.2 МБ**, кэш `max-age=86400` |
| `main.dart.js` | ~2.3 МБ gzip / ~6.8 МБ raw | **~1.34 МБ gzip / ~4.9 МБ raw** |
| Шрифты TTF | Inter 877 КБ без gzip | Inter **~231 КБ**, gzip **~132 КБ**, MIME `font/ttf`, кэш 30 дней. woff2 нет |
| Геолокация на старте | Lighthouse fail | **Исправлено** (score 1) |
| Зум `user-scalable=no` | Flutter подменял viewport | Скрипт возвращает зум; Lighthouse a11y **1.00** |
| PWA orientation | `portrait-primary` | **`any`** |
| `/api/provider-gallery` | 301 → 404 Flask | Живой JSON `{"ok":true}`; upload отвечает 405 на GET (ожидаемо) |
| Splash timeout | 12 / 18 с | 40 / 45 с |
| Lighthouse Performance | 0.60 | 0.61 (метрики внутри лучше, оценка почти та же) |
| FCP / LCP | 1.1 с | 1.2 с (заставка) |
| Speed Index | 17.0 с | **10.7 с** |
| TTI | 23.7 с | **17.8 с** |
| TBT | 9 470 мс | **8 920 мс** |
| Трафик | 10 027 KiB / 35 req | **4 251 KiB / 29 req** |
| Best Practices | 0.79 | 0.75 — из‑за ошибок CSP в консоли |
| Accessibility | 0.92 | **1.00** |

---

## Что ещё не закрыто

1. **CanvasKit** — по-прежнему единственный рендер. WASM ~2.2 МБ gzip + JS ~1.3 МБ; TBT ~9 с. На слабом телефоне узкое место то же.
2. **CSP слишком узкий (новый регресс):** в консоли блокируются  
   `https://fonts.gstatic.com/.../roboto...woff2` и  
   `https://apis.google.com/js/api.js` (Firebase Auth).  
   Имеет смысл добавить в CSP: `https://fonts.gstatic.com`, `https://apis.google.com`, при необходимости `https://*.firebaseapp.com` в `frame-src` / `script-src`.
3. **`provider_public.phone`** открыт анонимам. Для «позвонить в СТО» это нормально; email/ИНН уже убраны.
4. **`services`** по-прежнему публичный каталог (без ПДн).
5. **Service Worker** всё ещё unregister — офлайна и мгновенного повторного захода нет.
6. **`main.dart.js`** — `no-cache`; wasm кэшируется сутки — хорошо.
7. **Галерея:** `Access-Control-Allow-Origin: *` на `/api/provider-gallery/`. Загрузка без проверки CORS с любого сайта; нужна проверка токена (снаружи не смотрели POST).
8. **`/api/provider-gallery` без слэша** редиректит на `/api/provider-gallery/health`, а не на сам API.
9. **Сертификат** до 15 сентября 2026 — следить за продлением.
10. **`localhost`** остаётся в Firebase authorized domains.
11. Иконка splash **154 КБ** PNG без смены.

---

## Первичный осмотр 13.08 (для истории)

---

## Что это за приложение

Онлайн-запись в автосервис: мойка, шиномонтаж, ремонт, ТО, диагностика, эвакуация, детейлинг, доп. оборудование.

Клиентские маршруты: `/`, `/login`, `/register`, `/profile`, `/garage`, `/favorites`, `/bookings_history`, `/nearby_providers`, `/promotions`.

Кабинеты: `/provider/panel`, `/provider/web`, `/provider/finance`, `/register_provider`, `/admin/panel`, `/admin/company`.

Данные: Firebase Auth (authorized domains: `sferaauto24.ru`, `localhost`, `*.firebaseapp.com` / `*.web.app`). Firestore. Прокси `/__firebase_proxy/identitytoolkit` и `/__firebase_proxy/securetoken` — чтобы обойти блокировщики `googleapis.com`.

---

## Безопасность

### Критично: публичное чтение `providers`

Неавторизованный запрос к Firestore `documents/providers` возвращает документы целиком.

В полях есть не только витрина (название, рейтинг, описание), но и данные, которые не должны быть у любого анонима:

- телефон, email, ФИО владельца, `ownerUid`
- адрес, координаты
- ИНН, ОГРН, юр. имя, правовая форма
- статус подписки, триал, автопродление, заявки на тариф

Коллекция `services` тоже читается без входа — для прайса маркетплейса это может быть задумано. `users`, `bookings`, `orders`, `vehicles`, `staff` снаружи закрыты (403) — это плюс.

**Что сделать:** в правилах оставить публичными только поля витрины (или отдельную коллекцию `publicProviders`). Телефон/email/ИНН/подписку — только владельцу, админу и сценарию записи после согласия. Включить App Check.

### Высокий: нет защитных заголовков на HTML

Ответ главной:

- `server: nginx/1.18.0 (Ubuntu)` — версия 2020 года, известны уязвимости HTTP/2; лучше скрыть `server` и обновить nginx
- нет `Strict-Transport-Security`
- нет `Content-Security-Policy`
- нет `X-Frame-Options` / `frame-ancestors` на HTML (кликджекинг оболочки)
- нет `Referrer-Policy`, `Permissions-Policy`

HTTP→HTTPS редирект 301 есть. TLS 1.3 / 1.2, TLS 1.0/1.1 выключены. Сертификат Let’s Encrypt до **15 сентября 2026**, SAN: `sferaauto24.ru` и `www.sferaauto24.ru`. Нужен автопродление (certbot).

### Высокий: `www` не в Firebase authorized domains

В Auth разрешён `sferaauto24.ru`, но **нет** `www.sferaauto24.ru`. При этом www отдаёт тот же сайт **без редиректа** на apex, а sitemap содержит оба хоста.

Итог: вход/регистрация с `www` могут ломаться; дубли страниц для поиска.

**Что сделать:** 301 `www` → apex (или наоборот) и добавить выбранный хост в authorized domains. Убрать лишний URL из sitemap.

В authorized domains есть `localhost` — нормально для разработки, для продакшена лучше App Check и ограничения ключа по HTTP referrer.

### Средний: SPA отдаёт 200 HTML на несуществующие пути

`/.git/HEAD`, `/.env`, `/main.dart.js.map`, `/phpinfo.php` и т.п. получают **тот же index.html (200)**, а не 404. Сканеры и поисковики считают, что файлы есть. Реальных `.git` / `.env` в выдаче не видно (это HTML приложения).

`/assets/AssetManifest.json` тоже HTML, рабочий манифест — `AssetManifest.bin.json`.

**Что сделать:** `try_files` для статики, 404 для неизвестных файлов с расширениями, HTML только для маршрутов без точки.

### Средний: сразу запрос геолокации

Lighthouse: `geolocation` при загрузке, не по кнопке «найти СТО рядом». На телефоне это системный диалог без контекста, часть пользователей откажет и уйдёт.

### Средний: сломанный API галереи

`/api/provider-gallery` → nginx 301 на `/api/provider-gallery/` → **404 Werkzeug/Flask**. Эндпоинт есть в клиенте, на сервере не работает. `/media/providers/` — 403 (листинг закрыт — хорошо).

### Низкий / наблюдения

- Веб-ключ Firebase лежит в `main.dart.js` (так устроен клиент Firebase). Ограничить ключ доменом и App Check.
- Имя пакета `uclient_app` и опечатка проекта `uclieant-app` светятся в `version.json` и в скриптах.
- Source map для `main.dart.js` с сайта не отдаётся (хорошо для продакшена).
- Прокси Firebase отвечает CORS с чужого Origin на OPTIONS — это ответ Google через прокси; держать прокси только на `identitytoolkit` / `securetoken`, без произвольных URL.

Запись в Firestore и создание аккаунтов в этом аудите не проверялись.

---

## Скорость (Lighthouse, мобильный профиль)

| Метрика | Значение | Смысл |
|---|---|---|
| Performance | 0.60 | Завышен заставкой |
| FCP / LCP | 1.1 с | Это HTML-splash, не готовое приложение |
| Speed Index | 17.0 с | Долго «оживает» |
| TTI | 23.7 с | Интерактивность |
| TBT | 9 470 мс | Главный поток забит JS/CanvasKit |
| CLS | 0 | Стабильно |
| TTFB документа | 190 мс | Сервер отвечает быстро |
| Accessibility | 0.92 | |
| Best Practices | 0.79 | |
| SEO | 1.00 | Оболочка HTML |
| Трафик | **~10 027 KiB**, 35 запросов | Тяжело для 3G/4G |

Главные байты:

| Ресурс | Передача | Проблема |
|---|---|---|
| `canvaskit/chromium/canvaskit.wasm` | **~5.8 МБ** | WASM **без gzip/brotli** |
| `main.dart.js` | **~2.3 МБ** gzip (~6.8 МБ raw) | Один dart2js-бандл, `cache-control: no-cache` |
| `Inter-Regular.ttf` | **877 КБ** | TTF, без сжатия, MIME `octet-stream` |
| `Rubik-Regular.ttf` | **360 КБ** | То же |
| ещё 4 шрифта TTF/OTF | ~200 КБ | Можно subset + woff2 |
| `Icon-512.png` | 154 КБ | Тяжёлый splash/OG |

Gzip для HTML и JS включён. Для `.wasm` и `.ttf` — нет (экономия по Lighthouse **~3.3 МБ** только сжатием).

`main.dart.js` и wasm каждый раз revalidate (`no-cache` / `no-store` на bootstrap). При обновлении приложения это осторожно, для ежедневных визитов — лишние запросы.

Service Worker на сайте **снимает сам себя** (`flutter_service_worker.js` + cleanup в `index.html`). Офлайн и повторный заход с диска не ускоряются. В комментариях HTML видно, что так чинили белый экран CanvasKit на iOS.

Заставка снимается сама через **12 с** (для `/provider/panel` — 18 с), даже если движок ещё не готов — риск пустого экрана на слабом телефоне.

---

## ПК, ноутбуки, планшеты, телефоны

Что уже сделано хорошо:

- `viewport` + `viewport-fit=cover`, safe-area на заставке
- тёмная/светлая тема до старта Flutter
- PWA: манифест, apple-touch-icon, `mobile-web-app-capable`
- `touch-action: manipulation` (меньше дабл-тап зума)
- noscript-текст, JSON-LD, скрытый SEO-блок

Узкие места по устройствам:

1. **Телефон / слабый Android:** CanvasKit + 7 МБ JS на CPU. Нет сборки HTML-renderer / skwasm в `buildConfig` — только `dart2js` + `canvaskit`. На слабых устройствах это главный риск.
2. **Мобильный интернет:** ~10 МБ до работы. На тарифе и в метро заставка будет крутиться долго.
3. **Планшет / ПК альбом:** в манифесте `"orientation": "portrait-primary"`. Установленное PWA может не поворачиваться. Для веба на ноутбуке лучше `any`.
4. **Доступность:** после старта Flutter подменяет viewport на `maximum-scale=1.0, user-scalable=no`. Людям с плохим зрением нельзя увеличить. Lighthouse a11y падает на этом.
5. **Геолокация на старте** — плохо на iOS/Android (системный диалог).
6. **www vs apex** — разные origin для Auth и localStorage темы.
7. **Установка на домашний экран iOS** уже ломалась (cleanup SW v3 в коде) — PWA нельзя считать стабильным без отдельного прогона Safari/Chrome Android/iPad.

CanvasKit рисует в canvas: системный поиск по странице, переводчик, зум браузера и часть SEO живого UI работают хуже, чем у обычного HTML.

---

## Прочие проверки (обычно входят в такой осмотр)

| Проверка | Результат |
|---|---|
| HTTPS и редирект с HTTP | Да |
| Смешанный контент | Не видно на главной |
| Cookies | На главной не ставятся |
| Листинг каталогов `/canvaskit/`, `/assets/` | 403 |
| `robots.txt` / `sitemap.xml` | Есть, валидны; sitemap дублирует www |
| `security.txt` | Нет (SPA HTML) |
| Карта исходников продакшена | Не отдаётся |
| Консоль браузера (Lighthouse) | Без ошибок на прогоне |
| Back/forward cache | Страница его ломает |
| Deprecated API | `Intl.v8BreakIterator` в Flutter |

---

## Перечень узких мест (приоритет)

1. **Firestore `providers` целиком публичен** — ПДн и реквизиты СТО.
2. **CanvasKit WASM ~5.8 МБ без сжатия** — старт на телефоне.
3. **`main.dart.js` ~2.3 МБ gzip, TTI ~24 с, TBT ~9.5 с.**
4. **Шрифты TTF (Inter 877 КБ + Rubik 360 КБ)** без woff2 и без gzip.
5. **Нет HSTS, CSP, frame-ancestors** + старый nginx 1.18.0.
6. **www не редиректится и нет в Firebase domains** — логин и дубли.
7. **Геолокация при загрузке.**
8. **PWA: SW отключён, orientation portrait, зум запрещён Flutter.**
9. **Тяжёлые ассеты с коротким/никаким кэшем** (`main.dart.js`, wasm, bootstrap `no-store`).
10. **Сломан `/api/provider-gallery`**, VIN-прокси в клиенте есть, снаружи отдаёт HTML SPA.
11. **Catch-all 200** на любые URL.
12. **Автоскрытие splash через 12 с** — белый экран на медленной сети.

---

## Что чинить в первую очередь

1. Сузить Firestore rules + вынести публичную витрину.
2. Включить gzip/brotli для `wasm` и шрифтов; отдать шрифты как **woff2 subset**.
3. Собрать Flutter с более лёгким рендером для веба (skwasm или html) или отложенная загрузка CanvasKit.
4. 301 www→apex, домен в Firebase, HSTS, CSP, скрыть версию nginx, обновить nginx.
5. Геолокацию — только по жесту. Вернуть зум (`user-scalable`). `orientation: any`.
6. Починить `/api/provider-gallery` или убрать вызов.
7. Кэш: длинный cache для wasm/шрифтов/иконок с версией в URL; HTML оставить `no-cache`.

Повторный прогон после правок: Lighthouse mobile + ручной Safari iPhone / Chrome Android / iPad / десктоп Chrome, и повторная проверка правил Firestore без авторизации.
