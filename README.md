# Effective Mobile Test Task

---

# en English version

## Stack

- Docker
    
- Docker Compose
    
- Nginx (reverse proxy)
    
- Python (http.server)
    

---

## Run project

```bash
docker compose up --build -d
```

---

## Check application

```bash
curl http://localhost
```

Expected output:

```
Hello from Effective Mobile!
```

---

## Architecture

```
Client → Nginx (port 80) → Backend (port 8080)
```

### Description

- **Nginx** acts as a reverse proxy and accepts incoming HTTP requests on port 80
    
- Requests are forwarded to the backend service via internal Docker network
    
- **Backend** is a simple Python HTTP server
    
- Backend is NOT exposed to the host system
    

---

## Security decisions

- Backend runs as **non-root user**
    
- Containers use **read-only filesystem**
    
- Enabled **no-new-privileges**
    
- Backend is accessible only inside docker network
    
- Only nginx exposes port to host
    

---

## Features

- Healthcheck for backend service
    
- Internal Docker network
    
- Clean project structure
    
- Minimal Docker image (python:slim)
    
- Nginx reverse proxy with proper headers
    

---

## Project structure

```
.
├── backend/
│   ├── Dockerfile
│   └── app.py
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
├── README.md
└── .gitignore
```

---

## How it works

1. Client sends request to `localhost:80`
    
2. Nginx receives request
    
3. Nginx proxies request to `backend:8080`
    
4. Backend returns response
    
5. Nginx returns response to client
    

---

# ru Русская версия

## Стек

- Docker
    
- Docker Compose
    
- Nginx (reverse proxy)
    
- Python (http.server)
    

---

## Запуск проекта

```bash
docker compose up --build -d
```

---

## Проверка работы

```bash
curl http://localhost
```

Ожидаемый результат:

```
Hello from Effective Mobile!
```

---

## Архитектура

```
Клиент → Nginx (порт 80) → Backend (порт 8080)
```

### Описание

- **Nginx** принимает входящие HTTP-запросы на порт 80
    
- Запросы проксируются к backend через внутреннюю docker-сеть
    
- **Backend** — простой HTTP-сервер на Python
    
- Backend НЕ доступен напрямую с хоста
    

---

## Безопасность

- Backend запускается от **non-root пользователя**
    
- Контейнеры используют **read-only файловую систему**
    
- Включён **no-new-privileges**
    
- Backend доступен только внутри docker-сети
    
- Только nginx публикует порт наружу
    

---

## Особенности

- Реализован healthcheck
    
- Используется внутренняя docker-сеть
    
- Чистая структура проекта
    
- Минимальный Docker-образ (python:slim)
    
- Nginx как reverse proxy с корректными заголовками
    

---

## Структура проекта

```
.
├── backend/
│   ├── Dockerfile
│   └── app.py
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
├── README.md
└── .gitignore
```

---

## Как это работает

1. Клиент отправляет запрос на `localhost:80`
    
2. Nginx принимает запрос
    
3. Nginx проксирует запрос на `backend:8080`
    
4. Backend формирует ответ
    
5. Nginx возвращает ответ клиенту
