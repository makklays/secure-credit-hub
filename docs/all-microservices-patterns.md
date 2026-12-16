# The 17 main microservices patterns - Основные 17 паттернов микросервисов 

## Composition and Aggregation - Компоновка и агрегация
- API Gateway - API-шлюз
- Aggregator - Агрегатор
- BFF (Backend for Frontend) - бекенд для фронтенда 

## Resilience - Отказоустойчивость 
- Circuit Breaker - Предохранитель
- Retry - Повторный запрос
- Bulkhead - Изоляция отсеков (ресурсов) 

## Data management - Управление данными
- Database per Service - База данных на сервис
- Saga - Сага (хореография и оркестрация)
- CQRS - Разделение команд и запросов (чтение и записи)
- Transaction Outbox - Транзакционная исходящая таблица 
- Outbox Events - События outbox, которые ожидают отправки 
- Idempotency - Идемпотентность
- Event Sourcing - Хранение состояния через последовательность событий

## Infrastructure - Инфраструктура 
- Service Discovery - Обнаружение сервисов 
- Externalized Configuration - Внешняя конфигурация
- Distributed Tracing - Распределенная трассировка (X-Correlation-ID)
- Sidecar - Боковой контейнер
 
