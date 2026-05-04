# Product API with Redis Cache

REST API для управления продуктами с кэшированием через Redis. Приложение полностью соответствует предоставленному ТЗ, весь функционал реализован

## Требования

- Docker & Docker Compose

### Используемые технологии

- Laravel 13
- MySQL 8.0
- Redis
- Laravel Sanctum (аутентификация)
- Docker

## Инструкция по запуску

### 1. Клонировать репозиторий

git clone https://github.com/adelone/authentica.git
cd authentica
git checkout products-api

### 2. Создать файл .env

cp .env.example .env

### 3. Запустить контейнеры

docker compose up -d

### 4. Установить зависимости

docker exec laravel_php composer install

### 5. Сгенерировать ключ приложения

docker exec laravel_php php artisan key:generate

### 6. Выполнить миграции и сиды

docker exec laravel_php php artisan migrate --seed

### 7. Сгенерировать тестовый токен для проверки функционала, доступного только аутентифицированному пользователю

docker exec laravel_php php artisan app:create-test-token

## Тестирование кэша

docker exec laravel_php php artisan test --filter=ProductCacheTest
