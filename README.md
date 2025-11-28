# Product Catalog — Spring Boot + JPA + H2

REST API для управления каталогом товаров.

## 🚀 Функции
- Добавление товара: `POST /products?name=...&price=...&category=...`
- Получение всех товаров: `GET /products`
- Получение по ID: `GET /products/{id}`

## 🛠 Технологии
- Java 21
- Spring Boot 3.4
- Spring Data JPA
- H2 Database
- Maven

## ▶️ Как запустить
1. Выполнить: `mvn spring-boot:run`
2. Открыть: http://localhost:8080/products

## 💻 H2 Console
- Перейти: http://localhost:8080/h2-console
- JDBC URL: `jdbc:h2:mem:productsdb`
- User: `sa`
- Password: (оставить пустым)