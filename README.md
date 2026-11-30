# RE-SERVED - for testers

- [Русский](#русский)
- [Українська](#українська)
- [English](#english)

The builds are downloaded from `https://github.com/re-served/re-served/releases/latest/download` (the latest release of
https://github.com/re-served/re-served); the module hub channel is `https://re-served.github.io/hub/`.

---

## Русский

### Что это
RE-SERVED - это свой сервер для обычного, неизменённого клиента Lampa. Одна программа на вашем компьютере,
Raspberry Pi или сервере: вы ставите её дома, и Lampa на телевизоре, телефоне и компьютере берёт всё из неё.
Сборки пока тестовые: что-то может не работать, и нам нужно знать что.

### Установка (одна строка)
- Linux и Raspberry Pi (нужны root, systemd, curl или wget):

  ```
  curl -fsSL https://github.com/re-served/re-served/releases/latest/download/install.sh | sudo sh
  ```

  Если адрес надо указать явно: `curl -fsSL https://github.com/re-served/re-served/releases/latest/download/install.sh | sudo sh -s -- --from https://github.com/re-served/re-served/releases/latest/download`.
  Удаление: `sudo sh install.sh --uninstall` (с `--purge` - ещё и адрес обновлений).
- Windows (PowerShell от имени администратора):

  ```
  powershell -ExecutionPolicy Bypass -File install.ps1 -From https://github.com/re-served/re-served/releases/latest/download
  ```

  Скрипт `install.ps1` скачайте с того же адреса: `https://github.com/re-served/re-served/releases/latest/download/install.ps1`.
  Сборка не подписана сертификатом Windows: SmartScreen может написать «Windows protected your PC» - нажмите «More info», затем «Run anyway».
  Удаление: `-Uninstall` (с `-Purge` - ещё и адрес обновлений).
- macOS: сборки для macOS есть среди файлов выпуска, но установщика для macOS пока нет и на реальном Mac сборка не
  проверялась. Если хотите попробовать, напишите нам - подскажем.

Установщик проверяет размер и контрольную сумму скачанного файла. Первая установка верит самому скрипту; все
следующие обновления ядро проверяет само по подписи.

### Первый вход
На самом компьютере, где стоит ядро, вход только по одноразовой ссылке: ярлык «Открыть админку RE-SERVED» (Windows)
или команда `re-served admin-open`, для Lampa - `re-served lampa-open`. Пароля, который можно ввести «с этого же
компьютера», нет - так задумано. Подробно по устройствам: страница `/add` на самом ядре и `CHECKLIST.md`.

### Обновления
Ядро само раз в ночь (с 03:00 до 05:00) ищет новый подписанный выпуск, ставит его, перезапускается, проверяет себя и
при неудаче возвращает прежнюю сборку. Ничего неподписанного не ставится. Можно выключить ночную установку или
нажать «обновить сейчас» в админке (System).

### Как сообщить о проблеме
Пришлите: версию (команда `re-served version`, или раздел о ядре в настройках Lampa), систему (Windows / Linux /
Raspberry Pi и модель), что вы нажали, что увидели и что ожидали. Если можно - вывод `re-served doctor` (он ничего
секретного не печатает, но просмотрите его сами).
Никогда не присылайте: токены, cookie, PIN-коды, одноразовые ссылки, адреса вашего дома и вашей сети.

### Что и когда уходит наружу
Ядро само обращается только к этим внешним адресам:
- адрес выпусков `https://github.com/re-served/re-served/releases/latest/download` (установщик задаёт его адресом обновлений): ночная проверка и скачивание обновлений; при
  адресе GitHub скачивание может перейти на файловые хосты GitHub (`release-assets.githubusercontent.com`,
  `objects.githubusercontent.com`);
- канал хаба модулей `https://re-served.github.io/hub/` (включён по умолчанию; выключается в админке на странице хаба пустым адресом,
  это настройка `modules.channel`) и его зеркала: подписанный список модулей;
- при первом запуске: `codeload.github.com`, откуда ядро берёт закреплённые файлы Lampa;
- TMDB (`api.themoviedb.org`, `image.tmdb.org`): описания и постеры;
- публичные списки для главной (Simkl, AniList, Wikidata) и базы пропуска заставок (skipdb, introdb, haglund.dev,
  aniskip); Wikidata (`query.wikidata.org`) ядро спрашивает раз в неделю, начиная с первого запуска;
- `api.github.com` и сайты, которые вы сами добавили как источники модулей;
- источники, которые вы включили, и индексы торрентов: торренты по умолчанию выключены;
- Telegram (`api.telegram.org`): только если вы сами подключили своего бота.

Полный живой список с тем, куда ходил каждый запрос, - страница «Хосты» в админке. Ядро ничего не отправляет «домой»
к нам: проверки лицензии и активации нет.

---

## Українська

### Що це
RE-SERVED - це власний сервер для звичайного, незміненого клієнта Lampa. Одна програма на вашому комп'ютері,
Raspberry Pi або сервері: ви ставите її вдома, і Lampa на телевізорі, телефоні та комп'ютері бере все з неї.
Збірки поки що тестові: щось може не працювати, і нам треба знати що.

### Встановлення (один рядок)
- Linux і Raspberry Pi (потрібні root, systemd, curl або wget):

  ```
  curl -fsSL https://github.com/re-served/re-served/releases/latest/download/install.sh | sudo sh
  ```

  Якщо адресу треба вказати явно: `curl -fsSL https://github.com/re-served/re-served/releases/latest/download/install.sh | sudo sh -s -- --from https://github.com/re-served/re-served/releases/latest/download`.
  Видалення: `sudo sh install.sh --uninstall` (з `--purge` - ще й адреса оновлень).
- Windows (PowerShell від імені адміністратора):

  ```
  powershell -ExecutionPolicy Bypass -File install.ps1 -From https://github.com/re-served/re-served/releases/latest/download
  ```

  Скрипт `install.ps1` завантажте з тієї самої адреси: `https://github.com/re-served/re-served/releases/latest/download/install.ps1`.
  Збірка не підписана сертифікатом Windows: SmartScreen може написати «Windows protected your PC» - натисніть «More info», потім «Run anyway».
  Видалення: `-Uninstall` (з `-Purge` - ще й адреса оновлень).
- macOS: збірки для macOS є серед файлів випуску, але встановлювача для macOS поки немає, і на справжньому Mac збірку
  не перевіряли. Якщо хочете спробувати, напишіть нам - підкажемо.

Встановлювач перевіряє розмір і контрольну суму завантаженого файлу. Перше встановлення довіряє самому скрипту; усі
наступні оновлення ядро перевіряє само за підписом.

### Перший вхід
На самому комп'ютері, де стоїть ядро, вхід лише за одноразовим посиланням: ярлик «Открыть админку RE-SERVED»
(Windows) або команда `re-served admin-open`, для Lampa - `re-served lampa-open`. Пароля, який можна ввести «з цього
самого комп'ютера», немає - так задумано. Докладно по пристроях: сторінка `/add` на самому ядрі та `CHECKLIST.md`.

### Оновлення
Ядро саме раз на ніч (з 03:00 до 05:00) шукає новий підписаний випуск, ставить його, перезапускається, перевіряє
себе і в разі невдачі повертає попередню збірку. Нічого непідписаного не ставиться. Нічне встановлення можна
вимкнути або натиснути «оновити зараз» в адмінці (System).

### Як повідомити про проблему
Надішліть: версію (команда `re-served version` або розділ про ядро в налаштуваннях Lampa), систему (Windows / Linux /
Raspberry Pi і модель), що ви натиснули, що побачили і чого очікували. Якщо можна - вивід `re-served doctor` (він
нічого секретного не друкує, але перегляньте його самі).
Ніколи не надсилайте: токени, cookie, PIN-коди, одноразові посилання, адреси вашого дому та вашої мережі.

### Що і коли йде назовні
Ядро саме звертається лише до цих зовнішніх адрес:
- адреса випусків `https://github.com/re-served/re-served/releases/latest/download` (встановлювач задає її адресою оновлень): нічна перевірка та завантаження оновлень; для адреси
  GitHub завантаження може перейти на файлові хости GitHub (`release-assets.githubusercontent.com`,
  `objects.githubusercontent.com`);
- канал хабу модулів `https://re-served.github.io/hub/` (увімкнений за замовчуванням; вимикається в адмінці на сторінці хабу порожньою
  адресою, це налаштування `modules.channel`) і його дзеркала: підписаний список модулів;
- при першому запуску: `codeload.github.com`, звідки ядро бере закріплені файли Lampa;
- TMDB (`api.themoviedb.org`, `image.tmdb.org`): описи та постери;
- публічні списки для головної (Simkl, AniList, Wikidata) і бази пропуску заставок (skipdb, introdb, haglund.dev,
  aniskip); Wikidata (`query.wikidata.org`) ядро питає раз на тиждень, починаючи з першого запуску;
- `api.github.com` і сайти, які ви самі додали як джерела модулів;
- джерела, які ви ввімкнули, та індекси торентів: торенти за замовчуванням вимкнені;
- Telegram (`api.telegram.org`): лише якщо ви самі підключили свого бота.

Повний живий список із тим, куди ходив кожен запит, - сторінка «Хости» в адмінці. Ядро нічого не надсилає «додому»
до нас: перевірки ліцензії та активації немає.

---

## English

### What it is
RE-SERVED is a self-hosted backend for the stock, unmodified Lampa client. One program on your own computer,
Raspberry Pi or server: you install it at home, and Lampa on your TV, phone and computer gets everything from it.
These builds are for testing: something may not work, and we need to know what.

### Install (one line)
- Linux and Raspberry Pi (needs root, systemd, curl or wget):

  ```
  curl -fsSL https://github.com/re-served/re-served/releases/latest/download/install.sh | sudo sh
  ```

  To give the address explicitly: `curl -fsSL https://github.com/re-served/re-served/releases/latest/download/install.sh | sudo sh -s -- --from https://github.com/re-served/re-served/releases/latest/download`.
  Uninstall: `sudo sh install.sh --uninstall` (`--purge` also removes the kept update address).
- Windows (PowerShell run as Administrator):

  ```
  powershell -ExecutionPolicy Bypass -File install.ps1 -From https://github.com/re-served/re-served/releases/latest/download
  ```

  Download `install.ps1` from the same address: `https://github.com/re-served/re-served/releases/latest/download/install.ps1`.
  The build is not code-signed for Windows: SmartScreen may say "Windows protected your PC" - choose "More info", then "Run anyway".
  Uninstall: `-Uninstall` (`-Purge` also removes the kept update address).
- macOS: builds for macOS are among the release files, but there is no macOS installer yet and the build has not
  been tried on a real Mac. If you want to try it, write to us and we will help.

The installer checks the size and checksum of what it downloads. The first install trusts the script itself; every
later update is verified by the core against our signature.

### First sign-in
On the computer that runs the core, sign-in is only a one-time link: the shortcut "Открыть админку RE-SERVED"
(Windows) or the command `re-served admin-open`, and for Lampa `re-served lampa-open`. There is no password you can
type "from this same computer" - that is on purpose. Per-device details: the `/add` page on the core itself and
`CHECKLIST.md`.

### Updates
Once a night (03:00 to 05:00) the core looks for a newer signed release by itself, installs it, restarts, checks
itself and goes back to the previous build if the check fails. Nothing unsigned is installed. You can switch the
night install off or press "update now" in the admin (System).

### How to report a problem
Send: the version (the command `re-served version`, or the core's about section in Lampa settings), the system
(Windows / Linux / Raspberry Pi and model), what you pressed, what you saw and what you expected. If you can, add the
output of `re-served doctor` (it prints nothing secret, but read it first).
Never send: tokens, cookies, PIN codes, one-time links, or the addresses of your home or network.

### What goes outside, and when
The core itself talks only to these outside hosts:
- the releases address `https://github.com/re-served/re-served/releases/latest/download` (the installer sets it as the update address): the nightly check and the download of updates;
  for a GitHub address the download may follow a redirect to GitHub's file hosts
  (`release-assets.githubusercontent.com`, `objects.githubusercontent.com`);
- the module hub channel `https://re-served.github.io/hub/` (on by default; turned off on the admin's hub page with an empty address, the
  setting `modules.channel`) and its mirrors: the signed module list;
- at its first start: `codeload.github.com`, where the core fetches the pinned Lampa files;
- TMDB (`api.themoviedb.org`, `image.tmdb.org`): descriptions and posters;
- the public charts for the home rows (Simkl, AniList, Wikidata) and the skip-segment databases (skipdb, introdb,
  haglund.dev, aniskip); Wikidata (`query.wikidata.org`) is asked once a week, from the first start;
- `api.github.com` and the sites you added yourself as module sources;
- the sources you enabled and the torrent indexes: torrents are off by default;
- Telegram (`api.telegram.org`): only if you connected your own bot.

The full live list, with where each request went, is the Hosts page in the admin. The core sends nothing "home" to
us: there is no licence or activation check.
