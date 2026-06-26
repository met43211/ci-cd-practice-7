# Практическая работа №7 — Микросервисы

Разработка и тестирование двух микросервисов на Flask с взаимодействием через REST API, контейнеризацией в Docker и API Gateway на Nginx.

## Структура проекта

```
├── auth_service/          # Сервис аутентификации (порт 5001)
│   ├── app.py
│   ├── test_auth.py
│   ├── requirements.txt
│   └── Dockerfile
├── orders_service/        # Сервис заказов (порт 5002)
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── docker-compose.yml
├── nginx.conf
└── README.md
```

## Сервисы

| Сервис         | Порт | Описание                          |
|----------------|------|-----------------------------------|
| Auth API       | 5001 | Аутентификация пользователей      |
| Orders API     | 5002 | Создание заказов                  |
| Nginx Gateway  | 80   | Единая точка входа для API        |

## Запуск

### Требования

- Docker
- Docker Compose

### Запуск всех сервисов

```bash
docker-compose up -d --build
```

Проверка статуса контейнеров:

```bash
docker-compose ps
```

Остановка:

```bash
docker-compose down
```

## API

### Auth API

**POST** `/login`

```json
{
  "username": "user1",
  "password": "password123"
}
```

Ответ при успехе (200):

```json
{
  "message": "Login successful",
  "token": "fake-jwt-token"
}
```

Тестовые пользователи:

| Username | Password     |
|----------|--------------|
| user1    | password123  |
| user2    | securepass   |

### Orders API

**POST** `/create_order`

Заголовок: `Authorization: Bearer <token>`

```json
{
  "item": "Laptop"
}
```

Ответ при успехе (201):

```json
{
  "message": "Order created",
  "order_id": 1
}
```

## Примеры запросов

### Напрямую к сервисам

**PowerShell:**

```powershell
# Auth API
Invoke-RestMethod -Uri http://localhost:5001/login -Method POST -ContentType "application/json" -Body '{"username":"user1","password":"password123"}'

# Orders API
Invoke-RestMethod -Uri http://localhost:5002/create_order -Method POST -ContentType "application/json" -Headers @{Authorization="Bearer fake-jwt-token"} -Body '{"item":"Laptop"}'
```

**curl:**

```bash
curl -X POST http://localhost:5001/login -H "Content-Type: application/json" -d "{\"username\":\"user1\",\"password\":\"password123\"}"

curl -X POST http://localhost:5002/create_order -H "Content-Type: application/json" -H "Authorization: Bearer fake-jwt-token" -d "{\"item\":\"Laptop\"}"
```

### Через Nginx API Gateway

**PowerShell:**

```powershell
Invoke-RestMethod -Uri http://localhost/auth/login -Method POST -ContentType "application/json" -Body '{"username":"user1","password":"password123"}'

Invoke-RestMethod -Uri http://localhost/orders/create_order -Method POST -ContentType "application/json" -Headers @{Authorization="Bearer fake-jwt-token"} -Body '{"item":"Phone"}'
```

**curl:**

```bash
curl -X POST http://localhost/auth/login -H "Content-Type: application/json" -d "{\"username\":\"user1\",\"password\":\"password123\"}"

curl -X POST http://localhost/orders/create_order -H "Content-Type: application/json" -H "Authorization: Bearer fake-jwt-token" -d "{\"item\":\"Phone\"}"
```

## Тестирование

Unit-тесты для Auth API находятся в `auth_service/test_auth.py`.

```bash
cd auth_service
python -m pip install -r requirements.txt
python -m pytest test_auth.py -v
```

## Архитектура

```
Клиент
   │
   ▼
Nginx (порт 80)
   ├── /auth/   → Auth Service (5001)
   └── /orders/ → Orders Service (5002)
                      │
                      └── REST → Auth Service (5001)
```

Orders API при создании заказа проверяет наличие заголовка `Authorization` и обращается к Auth Service для валидации.
