Version 1.0
===============

Данное api предназначено для взаимодействия с rest сервисом, который транслирует запросы от Мобильного и Десктопного интерфейсов пользователя, в SQL запросы к базе данных. Результат, полученный от запроса, передает обратно Мобильному и Десктопному интерфейсу.


## Ресурсы и запросы

    URL                           HTTP Method  Operation
    /rest/contacts                 GET          Returns an array of contacts
    /rest/contacts/:id             GET          Returns the contact with id of :id
    /rest/contacts                 POST         Adds a new contact and return it with an id attribute added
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