# Telegram Data LLM Bot

Telegram-бот для анализа датасетов с DeepSeek:

- бот принимает файл датасета и опциональный контекст в тексте сообщения (который можно установить до отправки файла)
- модель вызывается через `chat/completions` с tool `run_python`
- бот отправляет отчет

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

## Демонстрация

### Анализ с текстовым контекстом

<img width="620" height="762" alt="image" src="https://github.com/user-attachments/assets/02538169-e796-488c-9874-3a171e097eab" />

### Защита от prompt injection

<img width="621" height="598" alt="image" src="https://github.com/user-attachments/assets/805526b7-ce10-45c2-a3c4-40a8aee0292f" />
