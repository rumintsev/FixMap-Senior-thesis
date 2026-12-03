@startuml er
skinparam defaultFontName DejaVu Sans
skinparam dpi 130
skinparam shadowing false
skinparam classBackgroundColor #FFFFFF
skinparam classBorderColor #444444
skinparam ArrowColor #444444
hide circle
title Модель данных платформы (ER-диаграмма, нотация «воронья лапка», PostgreSQL)

entity "Пользователь\n(app_user)" as app_user {
  * id: uuid <<PK>>
  --
  * email : text <<UQ>>
  * password_hash : text
  * full_name : text
  * role : админ, диспетчер, исполнитель
}
entity "Категория\n(category)" as category {
  * id : uuid <<PK>>
  --
  * name : text
  * базовый приоритет (base_priority) : целое число
  * типовой срок, ч (typical_duration_h) : число
  * типовая стоимость (typical_cost) : число
}
entity "Исполнитель\n(executor)" as executor {
  * id : uuid <<PK>>
  --
  пользователь (user_id) : uuid <<FK>>
  * название (name) : text
  территория (territory) : многоугольник
}
entity "Специализация исполнителя\n(executor_category)" as executor_category {
  * исполнитель (executor_id) : uuid <<PK,FK>>
  * категория (category_id) : uuid <<PK,FK>>
}
entity "Обращение\n(request)" as request {
  * id : uuid <<PK>>
  --
  категория (category_id) : uuid <<FK>>
  исполнитель (executor_id) : uuid <<FK>>
  основное обращение (duplicate_of) : uuid <<FK>>
  * описание (description) : text
  * точка на карте (location) : геоточка
  * создано (created_at) : дата и время
  * статус (status) : список значений
  уверенность категории (category_confidence) : число
  сходство с основным (duplicate_similarity) : число
  срок, ч (est_hours) : число
  стоимость (est_cost) : число
  приоритет (priority_score) : число
}
entity "Журнал событий\n(event_log)" as event_log {
  * id: uuid <<PK>>
  --
  автор (user_id) : uuid <<FK>>
  * тип объекта (entity_type) : text
  * код объекта (entity_id) : uuid
  * действие (action) : text
  старое значение (old_value) : json
  новое значение (new_value) : json
  * время (created_at) : дата и время
}

app_user |o--o| executor : учётная запись
executor ||--o{ executor_category : специализации
category ||--o{ executor_category : исполнители
category |o--o{ request : категория
executor |o--o{ request : исполняет
request |o--o{ request : дубликаты
app_user |o--o{ event_log : автор

note as keys
  PK – первичный ключ (уникальный код строки).
  FK – внешний ключ (ссылка на другую таблицу).
  UQ – уникальное значение.
  Связи: «||» – ровно один, «|o» – ноль или один,
  «o{» – ноль или много.
end note
@enduml