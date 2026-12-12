# Денис Кужугет · Java Backend Developer

Стажируюсь в Сбере, разрабатываю сервисы обработки зарплатных реестров.
Учусь на направлении «Программная инженерия» в РТУ МИРЭА.

В личных проектах разбираюсь, как сохранить согласованность данных при
конкурентных запросах, сбоях и повторной доставке сообщений.

## Проекты

### [PayCore](https://github.com/GeTQuer/PayCore) · Платёжная система

Два сервиса для обработки платёжных команд и переводов через Kafka.
Для защиты от повторного списания использую идентификатор операции.
При встречных переводах блокирую счета в порядке UUID.

- [Тесты встречных переводов и проверка итоговых балансов](https://github.com/GeTQuer/PayCore/blob/main/payment-service/src/test/java/com/getquer/paycore/payment_service/concurrency/ConcurrentTransferTest.java)
- [Ограничения текущей реализации Outbox и план доработок](https://github.com/GeTQuer/PayCore/blob/main/ROADMAP.md)

Java 25 · Spring Boot · PostgreSQL · JDBC · Kafka · Liquibase · Testcontainers

### [Task Tracker](https://github.com/GeTQuer/MySpringProject) · Управление задачами

Пользователи работают со своими задачами, руководители — с задачами отдела.
Уведомления обрабатывает отдельный сервис. Отчёты формируются в фоне.

- [Загрузка страниц задач и связанных данных](https://github.com/GeTQuer/MySpringProject/blob/master/backend/src/main/java/com/getquer/tasktracker/service/TaskService.java#L37-L51)
- [Сборка и тестирование обоих сервисов в GitHub Actions](https://github.com/GeTQuer/MySpringProject/blob/master/.github/workflows/ci.yml)

Java 21 · Spring Security · Hibernate · PostgreSQL · Kafka · Redis · Docker Compose

## Контакты

[Telegram](https://t.me/Shontu)
