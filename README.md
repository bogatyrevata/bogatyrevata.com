## О проекте

### Запуск проекта

1. Создаём виртуальную среду:
```bash
   python3 -m venv .venv
```

2. Активируем виртуальную среду:
```bash
   source .venv/bin/activate
```

3. Прописываем нужные пакеты в `requirements.txt` и устанавливаем:
```bash
   pip install -r requirements.txt
```

4. Проверяем что установлено:
```bash
   pip list
```

5. Запускаем приложение:
```bash
   python main.py
```
6. Делаем базу данных, создаем суперпользователя, устанавливаем пароль, выдаем пользователю все права от базы данных. Проверяем, чтобы все данные о базе были внесены в .env
```bash
DB_HOST=localhost
DB_PORT=5433
DB_NAME=имя_твоей_базы
DB_USER=имя_пользователя
DB_PASSWORD=пароль
```

7. Инициализируем миграции Alembic
```bash
alembic init migrations

```

8. После того как созданы папки с миграциями, заходим в migrations/env.py и вставляем вот эти строки (не забывваем импортировать нужные пакеты)
```bash
# Добавляем эти три импорта
from dotenv import load_dotenv
import os
from database import Base

load_dotenv()

# Подставляем URL из .env
config = context.config

DB_URL = f"postgresql://{os.getenv('DB_USER')}:{os.getenv('DB_PASSWORD')}@{os.getenv('DB_HOST')}:{os.getenv('DB_PORT')}/{os.getenv('DB_NAME')}"
config.set_main_option('sqlalchemy.url', DB_URL)

if config.config_file_name is not None:
    fileConfig(config.config_file_name)
    
# Было None — меняем на Base.metadata
target_metadata = Base.metadata #тут указана модель Base что мы написали сами, из нее берутся данные
```

9. Создаем первую миграцию, к этому моменту должна быть уже добавлеа модель в database.py
```bash
alembic revision --autogenerate -m "create books table"
```

10. Применяем миграцию
```bash
alembic upgrade head
```

11. Если меняем что-то в модели, добавляем категорию, то не забываем сделать абгрейд миграций в базу данных
```bash
alembic revision --autogenerate -m "add category column"
alembic upgrade head
```
