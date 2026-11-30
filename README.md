# RE-SERVED

[Русский](#русский) · [Українська](#українська) · [English](#english)

---

## Русский

Свой сервер для Lampa. Ставите дома - Lampa на всех устройствах берёт всё из него. Сборки тестовые.

### Установка
Linux и Raspberry Pi (нужны curl или GNU wget 1.x; на Fedora - пакет `wget1`):

```
curl -fsSL https://github.com/re-served/re-served/releases/latest/download/install.sh | sudo sh
```

Windows: скачайте [install.ps1](https://github.com/re-served/re-served/releases/latest/download/install.ps1) и в
PowerShell от имени администратора выполните:

```
powershell -ExecutionPolicy Bypass -File install.ps1 -From https://github.com/re-served/re-served/releases/latest/download
```

Если SmartScreen предупредит - «More info», затем «Run anyway».

Удаление: `sudo sh install.sh --uninstall` (Linux) или `install.ps1 -Uninstall` (Windows).

### Вход
На этом же компьютере: ярлык «Открыть админку RE-SERVED» (Windows) или команда `re-served admin-open`.
Lampa: `re-served lampa-open`. Другие устройства: страница `/add` в ядре.

### Проблема?
Пришлите версию (`re-served version`), систему, что сделали и что увидели. Токены, пароли, PIN-коды и ссылки входа
не присылайте.

---

## Українська

Свій сервер для Lampa. Ставите вдома - Lampa на всіх пристроях бере все з нього. Збірки тестові.

### Встановлення
Linux і Raspberry Pi (потрібні curl або GNU wget 1.x; на Fedora - пакет `wget1`):

```
curl -fsSL https://github.com/re-served/re-served/releases/latest/download/install.sh | sudo sh
```

Windows: завантажте [install.ps1](https://github.com/re-served/re-served/releases/latest/download/install.ps1) і в
PowerShell від імені адміністратора виконайте:

```
powershell -ExecutionPolicy Bypass -File install.ps1 -From https://github.com/re-served/re-served/releases/latest/download
```

Якщо SmartScreen попередить - «More info», потім «Run anyway».

Видалення: `sudo sh install.sh --uninstall` (Linux) або `install.ps1 -Uninstall` (Windows).

### Вхід
На цьому ж комп'ютері: ярлик «Открыть админку RE-SERVED» (Windows) або команда `re-served admin-open`.
Lampa: `re-served lampa-open`. Інші пристрої: сторінка `/add` у ядрі.

### Проблема?
Надішліть версію (`re-served version`), систему, що зробили і що побачили. Токени, паролі, PIN-коди та посилання
входу не надсилайте.

---

## English

Your own server for Lampa. Install it at home - Lampa on every device gets everything from it. Test builds.

### Install
Linux and Raspberry Pi (needs curl or GNU wget 1.x; on Fedora, the `wget1` package):

```
curl -fsSL https://github.com/re-served/re-served/releases/latest/download/install.sh | sudo sh
```

Windows: download [install.ps1](https://github.com/re-served/re-served/releases/latest/download/install.ps1) and run
in PowerShell as Administrator:

```
powershell -ExecutionPolicy Bypass -File install.ps1 -From https://github.com/re-served/re-served/releases/latest/download
```

If SmartScreen warns you - "More info", then "Run anyway".

Uninstall: `sudo sh install.sh --uninstall` (Linux) or `install.ps1 -Uninstall` (Windows).

### Sign-in
On the same computer: the shortcut "Открыть админку RE-SERVED" (Windows) or the command `re-served admin-open`.
Lampa: `re-served lampa-open`. Other devices: the `/add` page on the core.

### A problem?
Send the version (`re-served version`), your system, what you did and what you saw. Never send tokens, passwords,
PIN codes or sign-in links.
