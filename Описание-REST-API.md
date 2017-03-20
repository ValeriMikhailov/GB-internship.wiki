Version 1.0
===============

Данное api предназначено для взаимодействия с rest сервисом, который транслирует запросы от Мобильного и Десктопного интерфейсов пользователя, в SQL запросы к базе данных. Результат, полученный от запроса, передает обратно Мобильному и Десктопному интерфейсу в форме json.


## Ресурсы и запросы

    URL                           HTTP Method  Operation
    /rest/user/{siteID}            GET          Возвращает общую статистику по сайту в виде массива объектов[{"siteId":1,"personName":"Жириновский","rank":206}, {"siteId":1,"personName":"Медведев","rank":226}]
    /rest/user/persons             GET          Возвращает список всех пользователей в виде массива объектов [{"id":3,"name":"Жириновский"},{"id":4,"name":"Зюганов"},{"id":2,"name":"Медведев"},{"id":1,"name":"Путин"}]
    /rest//user/sites              GET          Возвращает список всех пользователей в виде массива объектов [{"id":1,"name":"somewhere1.com"},{"id":2,"name":"somewhere2.com"},{"id":3,"name":"life.org"},{"id":5,"name":"life.ru"}]
    /rest/contacts/:id             PUT          Updates the contact with id of :id
    /rest/contacts/:id             PATCH        Partially updates the contact with id of :id
    /rest/contacts/:id             DELETE       Deletes the contact with id of :id

    /rest/contacts/:id/star        PUT          Adds to favorites  the contact with id of :id
    /rest/contacts/:id/star        DELETE       Removes from favorites  the contact with id of :id

    /api/contacts/:id/notes       GET          Returns the notes for the contact with id of :id
    /api/contacts/:id/notes/:nid  GET          Returns the note with id of :nid for the contact with id of :id
    /api/contacts/:id/notes       POST         Adds a new note for the contact with id of :id
    /api/contacts/:id/notes/:nid  PUT          Updates the note with id if :nid for the contact with id of :id
    /api/contacts/:id/notes/:nid  PATCH        Partially updates the note with id of :nid for the contact with id of :id
    /api/contacts/:id/notes/:nid  DELETE       Deletes the note with id of :nid for the contact with id of :id