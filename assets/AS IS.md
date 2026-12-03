@startuml as-is
skinparam defaultFontName DejaVu Sans
skinparam dpi 130
skinparam shadowing false
skinparam ArrowColor #444444
skinparam ActivityBackgroundColor #FFFFFF
skinparam ActivityBorderColor #444444
skinparam NoteBackgroundColor #FDECEA
skinparam NoteBorderColor #C0392B
title AS-IS – обработка обращения без платформы (UML, диаграмма активности)

|Житель|
start
:Сообщает о проблеме\n(звонок, почта, мессенджер);
|Диспетчер|
:Д1. Записывает обращение\nв журнал или таблицу;
:Д2. Вручную ищет\nпохожие записи;
if (Это повтор?) then (да)
  :Д3. Дописывает данные\nв существующую запись;
else (нет)
  :Д3. Вручную определяет\nкатегорию;
  :Д4. Оценивает срок и стоимость\n«на глаз»;
  :Д5. Выбирает исполнителя\nпо памяти и звонкам;
  :Д6. Назначает приоритет\nпо опыту;
  :Д7. Передаёт задачу по телефону\nили в мессенджере;
  |Исполнитель|
  :Выполняет работы;
  :Сообщает о результате\nпо телефону;
  |Диспетчер|
  :Д8. Вручную обновляет статус\nв таблице;
endif
|Житель|
:Узнаёт статус только\nпо повторному звонку;
stop
@enduml