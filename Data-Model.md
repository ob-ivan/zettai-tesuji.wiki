Доступ к данным осуществляется через модель `Ob_Ivan\Model`, в которой регистрируются сущности (`Entity`).

Сущности:
* Задача (Exercise)
* Тема (Theme)

Задача (Exercise)
===============
Рекорды являются объектами класса `Zettai\Exercise`.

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

Методы
------
* `Exercise __construct(array $data)`
* `void delete(int $exercise_id)`
* `Exercise get(int $exercise_id)`
* `integer getCount(boolean $includeHidden = false)`
* `[int => Exercise] getList(int $offset, int $limit, boolean $includeHidden = false)`
  * Cортировка по возрастанию номера.
* `integer getNewId()`
* `integer getNextId(int $exercise_id, boolean $includeHidden = false)`
* `integer getPrevId(int $exercise_id, boolean $includeHidden = false)`
* `integer getPage(int $exercise_id, int $per_page, boolean $includeHidden = false)`
* `Exercise modify(array $modification)`
  * Возвращает рекорд, отличающийся от текущего на указанные значения полей.
* `void set(Exercise $exercise)`

Theme
=====
В качестве рекордов используются значения типа `theme` из системы типов.

Атрибуты
--------
* номер (`theme_id : int, PK`)
* заголовок (`title : text`)
* скрытие на сайте (`is_hidden : boolean`)
* вступление (`intro : text`)
* начало диапазона задач (`min_exercise_id : int`)
* конец диапазона задач (`max_exercise_id : int`)
* доля задач, которую надо решить, чтобы считаться продвинутым игроком (`advanced_percentage : double`)
* доля задач, которую надо решить, чтобы считаться средним игроком (`intermediate_percentage : double`)
