Exercise entity represents a minimal entry in the book, i.e. an exercise, consisting of title, setting and answers.

Атрибуты
--------
* номер (`exercise_id : int, PK`)
* заголовок (`title : varchar`)
* скрытие на сайте (`is_hidden : boolean`)
* условие (`content : text`) --- json-контейнер для полей условия.

Поля условия
------------
* сдача (`kyoku : kyoku`)
* позиция (`position : wind`)
* ход (`turn : integer`)
* дора (`dora : tile`)
* очки (`score : string`)
* рука (`hand : tile`)
* набрал (`draw : tile`)
* ответы (`answer : abc -> answer`)
  * сброс (`discard : tile`)
  * пояснение (`comment : string`)
* правильный ответ (`best_answer : abc`)

Особенности
-----------
* Номер не является авто-инкрементным полем, его надо каждый раз вводить вручную.

Методы сущности
---------------
* `void delete(int $exercise_id)`
* `Exercise get(int $exercise_id)`
* `integer getCount(boolean $includeHidden = false)`
* `[int => Exercise] getList(int $offset, int $limit, boolean $includeHidden = false)`
  * Cортировка по возрастанию номера.
* `integer getNewId()`
* `integer getNextId(int $exercise_id, boolean $includeHidden = false)`
* `integer getPrevId(int $exercise_id, boolean $includeHidden = false)`
* `integer getPage(int $exercise_id, int $per_page, boolean $includeHidden = false)`
* `void set(Exercise $exercise)`

Методы рекорда
--------------
* `Exercise __construct(array $data)`
* `Exercise modify(array $modification)`
  * Возвращает рекорд, отличающийся от текущего на указанные значения полей.

