# 🛡️ AI-Bolit

Сканер **AI-Bolit** для поиска вредоносного и подозрительного кода в файлах сайта (режим CLI и веб).

Форк оригинального проекта [AI-Bolit от Ревизиум](http://revisium.com/ai/), разработанного Григорием Земсковым.
Оригинальный проект закрыт; компания Ревизиум объединилась с Infinity360.
Поддержку этого форка ведёт **[Павел Сайк](https://palpalych.ru/)** — ya@palpalych.ru.

## ✅ Требования

- 🐘 **PHP 7.4 — 8.6** (включая актуальные 8.3 / 8.4 / 8.6)
- `mbstring` — желательно; `curl` — для отправки JSON-отчёта в Telegram
- Для `scanner.php` дополнительно нужны `pdo_mysql` и доступ к MySQL

## 🚀 Основной сканер (`ai-bolit.php`)

Версия форка — **1.0.0**. Версии следуют схеме `MAJOR.MINOR.PATCH`: несовместимые изменения, обратно совместимые возможности и исправления соответственно. Теги версий имеют формат `vMAJOR.MINOR.PATCH`.

Версия и справка по аргументам:

```bash
php ai-bolit.php --version
php ai-bolit.php --help
```

Примеры:

```bash
php ai-bolit.php --mode=2
php ai-bolit.php --mode=1
php ai-bolit.php --path=/path/to/site/public_html/
php ai-bolit.php --memory=512M --size=900K --delay=500
php ai-bolit.php --path=/var/www/site --mode=2 --json_report=/tmp/report.json
```

> 📦 Рядом с `ai-bolit.php` должна лежать база **`AIBOLIT-WHITELIST.db`**, если вы используете белые списки из комплекта.

### Веб-доступ

В начале `ai-bolit.php` задайте константу `PASS` вместо плейсхолдера `????????????????`, иначе при открытии из браузера скрипт завершится с `Forbidden`.

## ⚙️ Дополнительные настройки

В начале файла `ai-bolit.php` находится блок настроек уведомлений — сразу после строки `define('PASS', ...)`.

### Уведомления в Telegram

Получите токен у [@BotFather](https://t.me/BotFather), узнайте chat_id через [@userinfobot](https://t.me/userinfobot):

```php
define('TELEGRAM_BOT_TOKEN', '123456:ABC-your-token');
define('TELEGRAM_CHAT_ID',   '123456789');  // или '@your_channel'
```

После завершения сканирования бот пришлёт сообщение с итогами (статус, путь, счётчики угроз).
Если при запуске указан `--json_report` и на сервере доступен `curl` — JSON-отчёт будет прикреплён к сообщению файлом.

### Уведомление по email (резервный вариант)

Используется, если Telegram не настроен. Требует рабочего `mail()` на сервере:

```php
define('NOTIFY_EMAIL',      'you@example.com');
define('NOTIFY_EMAIL_FROM', 'aibolit@yourserver.com');  // пусто — подставится localhost
```

### 🔁 Приоритет

**Telegram** → **Email** → ничего _(тихо, без ошибок)_

## 🗂Вспомогательный сканер каталога (`scanner.php`)

Скрипт обходит дерево файлов, сохраняет структуру в MySQL и может отправить отчёт о новых/удалённых/изменённых файлах.

**🔒 Секреты не хранятся в репозитории.** Скопируйте пример конфигурации и отредактируйте под себя:

```bash
cp scanner.config.example.php scanner.config.php
```

В PowerShell: `Copy-Item scanner.config.example.php scanner.config.php`

Файл `scanner.config.php` перечислен в `.gitignore` и не должен коммититься.

### Утечки в истории Git

Ранее в репозитории могли оказаться реальные пароли или пути. После перехода на `scanner.config.php` **смените пароли БД и другие секреты**. Если репозиторий публичный, рассмотрите очистку истории (`git filter-repo` / BFG) — обычный коммит не удаляет старые значения из прошлых ревизий.

## Прочее

- В корне лежит `.gitignore` (IDE, локальный конфиг сканера, `.env`).
- Опечатка в старых инструкциях: имя файла **`ai-bolit.php`**, не `ai-boilit.php`.

### English (CLI quick reference)

Full CLI power is available when running AI-Bolit locally or over SSH. PHP 7.4–8.6 is supported. Examples:

```bash
php ai-bolit.php --help
php ai-bolit.php --mode=2
php ai-bolit.php --path=/home/user/site/public_html/ --mode=2 --cms=wordpress
```

Batch scan of multiple site roots (Linux / macOS):

```bash
find /var/www/user/data/www -maxdepth 1 -type d -exec php ai-bolit.php --path={} --mode=2 \;
```
Репозиторий и документация поддерживаются **[студией Павла Сайка](https://palpalych.ru/)** — разработка сайтов, SEO и сопровождение проектов.

## Поддержать проект

Если сканер помог — угостите пивом 🙂

Поддержка мотивирует развивать проект, обновлять сигнатуры и поддерживать совместимость с новыми версиями PHP.

| Способ | Ссылка/счет                                                 |
|---|-------------------------------------------------------------|
| 💛 YooMoney | [yoomoney.ru/to/...](https://yoomoney.ru/to/41001143625740) |
| USDT в сети BEP20 | 0xE32491737ddFfD61040Eee5A7EFb6E08852b467D                  |
| USDT в сети TRC20 | TD4occjJ1iUemYNzQC46kPNZNAphjrNAdr                          |
| PayPal | saik.pavel.1981@gmail.com                                   |
| Webmoney | Z726875533081                                               |

Или просто напишите «спасибо» — тоже приятно: **ya@palpalych.ru**
