Пока что только одна сущность. Класс для доступа к данным пока тоже только один: `Zettai\Model`.

Задача (Mondai)
===============
Атрибуты
--------
* номер (`mondai_id : int, PK`)
* заголовок (`title : varchar`)
* скрытие на сайте (`is_hidden : boolean`)
* условие (`content : text`)

Особенности
-----------
* Номер не является авто-инкрементным полем, его надо каждый раз вводить вручную.
* На данный момент задачи не имеют ответов.
* Условие пока что представляется как сплошной текст без внутренней структуры.
* Отображения фишек нет, поэтому нет и разметки для них.

Методы
------
* `[mondai_id, title, is_hidden, content] getMondai(int $mondai_id)`
* `integer getMondaiCount(boolean $includeHidden)`
* `[# => [mondai_id, title, is_hidden]] getMondaiList(int $offset, int $limit, boolean $includeHidden)` --- сортировка по возрастанию номера.
* `integer getMondaiNextId()`
* `void deleteMondai(int $mondai_id)`
* `void setMondai([mondai_id, title, is_hidden, content] $mondai)`
