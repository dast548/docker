# Отчёт по лабораторной работе: Работа с Docker

**Дисциплина:** Технологии программирования  
**Тема:** Контейнеризация приложений с использованием Docker  
**Выполнил:** Орлов Александр ИУ8-22  

## Цель работы

Изучить технологию контейнеризации приложений с использованием Docker и Docker Compose.

## Часть I. Docker

### 1. Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

### 2. Сборка образа

```bash
docker build -t my-flask-app .
```

### 3. Запуск контейнера

```bash
docker run -d --name flask_container -p 5000:5000 my-flask-app
```

### 4. Копирование файла в контейнер

```bash
docker cp README.md flask_container:/home/README.md
```

### 5. Проверка файла внутри контейнера

```bash
docker exec -it flask_container /bin/bash
ls /home/
```

### 6. Остановка контейнера

```bash
docker stop flask_container
```

## Часть II. Docker Compose

### docker-compose.yml

```yaml
version: '3.8'

services:
  app:
    build: ./app
    container_name: flask_app
    ports:
      - "5000:5000"
    depends_on:
      db:
        condition: service_healthy
    env_file:
      - .env

  db:
    image: mysql:8.0
    container_name: mysql_container
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
    ports:
      - "3306:3306"
    volumes:
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  mysql_data:
```

### Запуск

```bash
docker compose up --build
```

### Результат

![приложение](screenshot.png)

## Выводы

В ходе лабораторной работы были изучены инструменты контейнеризации Docker и Docker Compose. Научился создавать Dockerfile, собирать образы, управлять контейнерами и организовывать многоконтейнерные приложения.
