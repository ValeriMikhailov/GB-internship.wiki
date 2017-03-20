Version 1.0
===============

Данное api предназначено для взаимодействия с rest сервисом, который транслирует запросы от Мобильного и Десктопного интерфейсов пользователя, в SQL запросы к базе данных. Результат, полученный от запроса, передает обратно Мобильному и Десктопному интерфейсу в форме json.


## Ресурсы и запросы

    URL                            HTTP Метод   Операция
    /rest/user/{siteID}            GET          Возвращает общую статистику по сайту в виде массива объектов[{"siteId":1,"personName":"Жириновский","rank":206}, {"siteId":1,"personName":"Медведев","rank":226}]
    /rest/user/persons             GET          Возвращает список всех пользователей в виде массива объектов [{"id":3,"name":"Жириновский"},{"id":4,"name":"Зюганов"},{"id":2,"name":"Медведев"},{"id":1,"name":"Путин"}]
    /rest/user/sites               GET          Возвращает список всех пользователей в виде массива объектов [{"id":1,"name":"somewhere1.com"},{"id":2,"name":"somewhere2.com"},{"id":3,"name":"life.org"}]
    /rest/user/{siteID}/{personID} GET          Возвращает ежедневную статистику в виде массива объектов [{"date":"2010-03-17","countNewPages":2},{"date":"2010-05-17","countNewPages":9}]
    /between?start=2010-03-07&end=...           в качестве параметров запроса принимаются даты в формате YYYY-MM-dd.Имена параметров start(начальная дата) и end(конечная дата)

    /rest/admin/person/{id}        GET          Возвращает имя личности по заданному id в виде {"id":1,"name":"Путин"}
    /rest/admin/person?name=...    POST         Создает личность и возвращает его id. В качестве параметра передается строка с именем личности. Имя параметра name
    /rest/admin/person/            PUT          Обновляет имя личности по заданному id В качестве параметра передается строка с именем личности. Имя параметра name
    {id}?name=...        
    /rest/admin/person/{id}        DELETE       Удаляет личность по заданному id.

    /rest/admin/person/{id}/       GET          Возвращает ключевые слова личности в виде массива объектов [{"id":1,"name":"Путина"},{"id":2,"name":"Путинy"},{"id":3,"name":"Путиным"},{"id":4,"name":"Путине"}]
    keywords
    /rest/admin/person/{id}/       POST         Создает ключевое слово личности с id. В качестве параметра передается строка с ключевым словом. Имя параметра name
    keywords?name=...
    /rest/admin/person/{id}/       PUT          Обновляет ключевое слово личности с id. В качестве параметра передается строка с ключевым словом. Имя параметра name
    keywords/{id}?name=...
    /api/contacts/:id/notes/:nid  PUT          Updates the note with id if :nid for the contact with id of :id
    /api/contacts/:id/notes/:nid  PATCH        Partially updates the note with id of :nid for the contact with id of :id
    /api/contacts/:id/notes/:nid  DELETE       Deletes the note with id of :nid for the contact with id of :id