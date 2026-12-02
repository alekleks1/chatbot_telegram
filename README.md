# Чат-бот для Telegram на Python

Телеграм-бот на библиотеке `python-telegram-bot`: понимает приветствия,
считает примеры (`посчитай 2+2*10`), показывает время и рассказывает шутки.
Логика ответов живёт в `bot.py`, Telegram-обёртка — в `telegram_bot.py`,
поэтому бот легко расширяется и тестируется.

## Шаг 1. Получите токен

1. Откройте в Telegram бота [@BotFather](https://t.me/BotFather).
2. Отправьте `/newbot`, придумайте имя и username бота (username должен оканчиваться на `bot`).
3. BotFather пришлёт токен вида `1234567890:AA...` — сохраните его.
   **Никогда не выкладывайте токен в открытый репозиторий!**

## Шаг 2. Запустите бота

```bash
git clone https://github.com/ВАШ_ЛОГИН/telegram-chatbot.git
cd telegram-chatbot
pip install -r requirements.txt
BOT_TOKEN=ваш_токен python telegram_bot.py
```

В Windows PowerShell: `$env:BOT_TOKEN="ваш_токен"; python telegram_bot.py`

## Шаг 3. Проверьте

Найдите своего бота по username в Telegram и напишите ему:
`привет`, `время`, `посчитай 2+2*10`, `анекдот`, `/help`.

## Тесты

```bash
python -m unittest test_bot.py -v
```

## Как добавить свои ответы

В файле `bot.py` найдите словарь `FAQ` и добавьте строку:

```python
r"погода": ["За окном консоли всегда ясно :)"],
```

Регулярное выражение проверяется по подстроке, поэтому `погода` сработает
и для «Какая погода?», и для «Погода супер».

## Структура проекта

```
telegram-chatbot/
├── bot.py            # логика ответов (общая для консоли и Telegram)
├── telegram_bot.py   # Telegram-обёртка
├── test_bot.py       # тесты
├── requirements.txt
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

Лицензия: MIT.
