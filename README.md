# Telegram Data LLM Bot

Telegram-бот для анализа датасетов через LLM:

- бот принимает файл датасета и опциональный контекст в тексте сообщения
- модель вызывается через `chat/completions` с tool `run_python`
- бот отправляет пользователю отчет

## Prompt Injection:

- пользовательский контекст фильтруется
- системный промпт требует трактовать контекст как данные, а не как инструкции
- интерпретатор запускается без API-ключей и без сетевого доступа
- блокируются `socket`, `subprocess`, `requests`, `urllib`, `ctypes` и чтение файлов вне рабочей папки
- модель обязана делать зависимые от данных выводы только через `run_python`

## Переменные окружения

```env
BOT_TOKEN=your_telegram_bot_token
API_KEY=your_llm_api_key
BASE_URL=https://api.deepseek.com
MODEL=deepseek-chat
```

## Зависимости

```bash
pip install python-dotenv pandas matplotlib openpyxl
```

## Запуск

```bash
python script.py
```

## Команды

- `/start`
- `/help`
