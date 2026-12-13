# Інструкція з розгортання

## 1. Вимоги
- Python 3.13 або новіший.
- Docker Desktop (для запуску через Docker).

## 2. Запуск без Docker

Встановити залежності:

```bash
pip install -r requirements.txt
```

Запустити проєкт:

```bash
python app.py
```

Відкрити в браузері:

http://127.0.0.1:5000

## 3. Запуск через Docker

Створити файл `.env` на основі `.env.example`.

Запустити:

```bash
docker compose up --build
```

Зупинити:

```bash
docker compose down
```

## 4. Перевірка роботи

Відкрити:

http://127.0.0.1:5000/health

Якщо сервер працює, він поверне відповідь про стан застосунку.

## 5. Використані технології
- Python
- Flask
- SQLite
- Docker
- Pytest
