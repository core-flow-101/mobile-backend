# Mobile Auth - Spring Boot приложение для аутентификации

Простое Spring Boot приложение для регистрации и аутентификации пользователей с использованием JWT токенов.

## Технологии

- Spring Boot 3.2.0
- Spring Security
- JWT (JSON Web Tokens)
- PostgreSQL
- Docker & Docker Compose

## Запуск приложения

### Вариант 1: С Docker Compose (рекомендуется)

```bash
cd mobile
docker-compose up -d
```

Приложение будет доступно по адресу: `http://localhost:8080`

### Вариант 2: Локально

1. Убедитесь, что PostgreSQL запущен на порту 5432
2. Создайте базу данных `mobile_auth`
3. Запустите приложение:

```bash
cd mobile
./gradlew bootRun
```

## API Endpoints

### Регистрация
```
POST /api/auth/register
Content-Type: application/json

{
  "username": "user123",
  "email": "user@example.com",
  "password": "password123"
}
```

**Ответ:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "username": "user123",
  "email": "user@example.com"
}
```

### Вход
```
POST /api/auth/login
Content-Type: application/json

{
  "username": "user123",
  "password": "password123"
}
```

**Ответ:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "username": "user123",
  "email": "user@example.com"
}
```

## Конфигурация

Настройки находятся в `src/main/resources/application.yml`:

- База данных: PostgreSQL на порту 5432
- JWT секрет: настраивается через переменную окружения `JWT_SECRET`
- JWT срок действия: 24 часа (86400000 мс)

## Использование в React Native

После успешной регистрации или входа, сохраните токен и используйте его в заголовке Authorization:

```
Authorization: Bearer <your-token>
```
