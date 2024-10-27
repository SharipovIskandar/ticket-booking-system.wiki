
Этот документ описывает, как использовать команды `CreateEventCommand` и `CreateTicketTypeCommand` для создания новых событий и типов билетов в вашем проекте Laravel.

## 1. Создание события с помощью CreateEventCommand

### 1.1. Описание команды

Команда `create:event` позволяет создавать новые события в базе данных.

### 1.2. Сигнатура команды

```bash
php artisan create:event {name} {date} {description?} {location?}
