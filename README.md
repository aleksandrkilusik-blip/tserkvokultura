# Церквокультура | Подкаст про віру, суспільство та культуру

Статичний сайт подкасту: чистий HTML + один CSS-файл, без фреймворків і збирачів. JS — кілька рядків у кінці `index.html` (поява блоків під час прокрутки й запуск відео після кліку).

```
404.html                сторінка «не знайдено»
scripts/update_episodes.py  оновлення випусків з YouTube (запускає .github/workflows/update-episodes.yml)
index.html              українська сторінка: обкладинка, про подкаст, 3 картки, останні випуски
en/index.html           англійська версія тієї ж сторінки (шляхи до assets — через ../)
assets/css/style.css    усі стилі; кольори — CSS-змінні в :root
assets/img/hero.jpg     фото обкладинки (1920×1280)
assets/img/og-default.jpg  прев'ю для Telegram і соцмереж
assets/img/logo-wordmark.png  логотип-напис (білий, прозорий фон) — заголовок сторінки
assets/img/logo-icon.png      значок «О» (білий, прозорий фон) — у шапці
assets/img/favicon-64.png, apple-touch-icon.png  іконки вкладки й телефона
```

## Публікація на GitHub Pages

Settings → Pages → Build and deployment → Source: **Deploy from a branch** → гілка **main**, папка **/ (root)** → Save.
Сайт: `https://aleksandrkilusik-blip.github.io/tserkvokultura/`. Усі посилання відносні, тому підшлях `/tserkvokultura/` працює.

## Дві мови

Українська версія — `index.html`, англійська — `en/index.html` (адреса `…/tserkvokultura/en/`). Перемикач **UA | EN** у шапці обох сторінок. В англійській версії назва подкасту — логотип **Church&Culture** (`logo-en-wide.png` в один рядок на комп’ютері, `logo-en-stacked.png` у два рядки на телефоні), а український логотип-напис стоїть менше під ним. Змінюючи текст на одній сторінці, оновіть і другу.

## Випуски оновлюються автоматично

Блок «Останні випуски» в `index.html` і `en/index.html` (між мітками `<!-- EPISODES:START -->` і `<!-- EPISODES:END -->`) заповнює скрипт `scripts/update_episodes.py`. **Вручну цей блок не редагуйте** — наступний запуск його перезапише.

- `.github/workflows/update-episodes.yml` запускає скрипт кожні 6 годин.
- Скрипт читає публічну RSS-стрічку каналу [@church_and_culture](https://www.youtube.com/@church_and_culture) (без API-ключа), пропускає Shorts і бере 3 найновіші відео: обкладинка, назва, дата.
- На англійській сторінці дати пишуться англійською, а назви випусків лишаються українськими, як на YouTube.
- Якщо є зміни — бот комітить обидві сторінки, і GitHub Pages сам публікує сайт.
- Запустити одразу: вкладка **Actions** → «Оновити випуски з YouTube» → **Run workflow**.
- Налаштування — у workflow: `EPISODE_COUNT` (скільки випусків), `CHANNEL_ID` (UC…, якщо колись не вдасться визначити канал за назвою).
- GitHub вимикає розклад, якщо в репозиторії 60 днів немає активності. Тоді прийде лист — увімкніть workflow у вкладці Actions однією кнопкою.

Перевірити скрипт локально на збереженій стрічці: `python3 scripts/update_episodes.py --feed feed.xml`.

## Кеш браузера

Стилі підключені як `style.css?v=5`. Після змін у `assets/css/style.css` збільште номер (`?v=6` …) в `index.html`, `en/index.html` і `404.html`, інакше браузери можуть показувати старий CSS.

## Перегляд локально

```
cd ..   # тека, де лежить tserkvokultura
python3 -m http.server 8000
# відкрийте http://localhost:8000/tserkvokultura/
```

Сайт перенесено зі сторінки `tserkvokultura.html` репозиторію `ukraine-for-christ`. Картка подкасту на сторінці «Ресурси» основного сайту веде сюди.
