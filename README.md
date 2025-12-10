# Telegram-бот сповіщень про оцінки з Google Sheets

Система автоматичних сповіщень про зміни оцінок у Google Sheets через Telegram бота з веб-інтерфейсом для перегляду оцінок.

## Особливості

- Автоматичні push-сповіщення при зміні оцінок
- Підтримка трьох ролей: студент, батько, мати
- Інтеграція з Google Sheets
- Веб-інтерфейс для перегляду оцінок
- Строга авторизація за ПІБ
- SQLite база даних
- Український інтерфейс
- Docker підтримка

## Структура проєкту

```
.        
├── main.py              # Головний файл запуску
├── bot.py               # Telegram бот з авторизацією
├── database.py          # Робота з БД SQLite
├── notifications.py     # Логіка розсилки сповіщень
├── webhook.py           # Webhook endpoint для Google Apps Script
├── web_app.py           # Веб-додаток для перегляду оцінок
├── google_sheets.py     # Інтеграція з Google Sheets API
├── init_data.py         # Скрипт для ініціалізації тестових даних
├── schema.sql           # SQL схема БД
├── gas_script.gs        # Google Apps Script для відстеження змін
├── requirements.txt     # Python залежності
├── Dockerfile           # Docker конфігурація
├── docker-compose.yml   # Docker Compose конфігурація
├── .env.example         # Приклад конфігурації
├── templates/           # HTML шаблони для веб-додатку
│   ├── login.html
│   ├── dashboard.html
│   └── grades.html
├── static/              # Статичні файли (CSS, JS)
└── data/                # Директорія для бази даних
```

## Встановлення

### Варіант 1: Локальний запуск

#### 1. Клонування та встановлення залежностей

```bash
git clone <repository-url>
cd <project-directory>
python -m venv venv
source venv/bin/activate  # На Windows: venv\Scripts\activate
pip install -r requirements.txt
```

#### 2. Налаштування конфігурації

Створіть файл `.env`:

```bash
cp .env.example .env
```

Відредагуйте `.env`:

```env
TELEGRAM_BOT_TOKEN=your_bot_token_here
PUBLIC_BASE_URL=https://your-server.com
APPS_SCRIPT_WEBHOOK_SECRET=your_secret_here
DATABASE_PATH=./data/grades.db
WEBHOOK_PORT=8080
WEB_PORT=8081
WEB_SECRET_KEY=your_random_secret_key_here
GOOGLE_CREDENTIALS_PATH=./credentials.json
```

**Опис змінних:**
- `TELEGRAM_BOT_TOKEN` - токен бота від @BotFather
- `PUBLIC_BASE_URL` - публічний URL вашого сервера (для webhook)
- `APPS_SCRIPT_WEBHOOK_SECRET` - секретний ключ для захисту webhook
- `DATABASE_PATH` - шлях до файлу бази даних
- `WEBHOOK_PORT` - порт для webhook сервера (за замовчуванням 8080)
- `WEB_PORT` - порт для веб-додатку (за замовчуванням 8081)
- `WEB_SECRET_KEY` - секретний ключ для шифрування сесій веб-додатку
- `GOOGLE_CREDENTIALS_PATH` - шлях до файлу credentials.json від Google

#### 3. Налаштування Google Sheets API

1. Перейдіть до [Google Cloud Console](https://console.cloud.google.com/)
2. Створіть новий проект або виберіть існуючий
3. Увімкніть Google Sheets API
4. Створіть Service Account
5. Завантажте JSON ключ і збережіть як `credentials.json`
6. Надайте доступ Service Account до вашої таблиці Google Sheets

#### 4. Створення директорії для даних

```bash
mkdir -p data
```


#### 5. Запуск проекту

```bash
python main.py
```

Після запуску будуть доступні:
- **Webhook сервер**: `http://localhost:8080`
- **Веб-додаток**: `http://localhost:8081`
- **Telegram бот**: працює в режимі polling

### Варіант 2: Запуск через Docker

#### 1. Підготовка

Створіть файл `.env` як описано вище та помістіть `credentials.json` в корінь проекту.

#### 2. Збірка та запуск

```bash
docker-compose up -d
```

#### 3. Перегляд логів

```bash
docker-compose logs -f
```

#### 4. Зупинка

```bash
docker-compose down
```

## Налаштування Google Apps Script

1. Відкрийте вашу Google Sheets таблицю
2. Перейдіть до **Розширення** → **Apps Script**
3. Скопіюйте вміст файлу `gas_script.gs`
4. Замініть `WEBHOOK_URL` на ваш публічний URL + `/webhook`
5. Замініть `SECRET` на значення з `.env` (`APPS_SCRIPT_WEBHOOK_SECRET`)
6. Збережіть та встановіть тригер на `onChange`

## Використання

### Telegram бот

1. Знайдіть вашого бота в Telegram
2. Натисніть `/start`
3. Введіть ваше ПІБ (повністю, як в таблиці)
4. Виберіть роль (студент/батько/мати)
5. Отримуйте сповіщення про зміни оцінок

### Веб-додаток

1. Відкрийте `http://localhost:8081` (або ваш публічний URL)
2. Увійдіть використовуючи ПІБ студента
3. Переглядайте оцінки в зручному інтерфейсі

## Структура бази даних

База даних SQLite містить наступні таблиці:
- `groups` - групи студентів
- `students` - студенти
- `users` - користувачі Telegram
- `grades` - оцінки
- `grade_history` - історія змін оцінок

Схема БД знаходиться в файлі `schema.sql`.

## Розробка

### Вимоги

- Python 3.11+
- SQLite 3
- Google Cloud Project з увімкненим Sheets API

### Залежності

Основні залежності:
- `aiogram` - Telegram Bot API
- `aiohttp` - асинхронний HTTP сервер
- `aiosqlite` - асинхронна робота з SQLite
- `google-api-python-client` - Google Sheets API
- `jinja2` - шаблонізатор для веб-додатку
- `python-dotenv` - робота зі змінними оточення

### Логування

Всі компоненти використовують стандартний модуль `logging` Python. Логи виводяться в консоль з рівнем `INFO`.

## Troubleshooting

### Бот не відповідає
- Перевірте правильність `TELEGRAM_BOT_TOKEN`
- Переконайтеся, що бот запущений

### Webhook не працює
- Перевірте доступність `PUBLIC_BASE_URL`
- Переконайтеся, що `APPS_SCRIPT_WEBHOOK_SECRET` співпадає в `.env` та Google Apps Script
- Перевірте логи на наявність помилок

### Веб-додаток не відкривається
- Переконайтеся, що порт `WEB_PORT` не зайнятий
- Перевірте, що `WEB_SECRET_KEY` встановлений в `.env`

### Помилки Google Sheets API
- Переконайтеся, що `credentials.json` існує та валідний
- Перевірте, що Service Account має доступ до таблиці
- Переконайтеся, що Google Sheets API увімкнений в проекті

## Безпека

- Ніколи не комітьте `.env` файл в репозиторій
- Тримайте `credentials.json` в секреті
- Використовуйте сильні секретні ключі
- Обмежте доступ до webhook через `APPS_SCRIPT_WEBHOOK_SECRET`
- Регулярно оновлюйте залежності



## Автор

Бологан Данііл

      
