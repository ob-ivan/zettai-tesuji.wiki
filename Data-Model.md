Доступ к данным осуществляется через один класс: `Zettai\Model`.

Задача (Exercise)
===============
Класс рекорда: `Zettai\Exercise`.

Атрибуты
--------
* номер (`exercise_id : int, PK`)
* заголовок (`title : varchar`)
* скрытие на сайте (`is_hidden : boolean`)
* условие (`content : text`) --- контейнер для полей условия.

Поля условия
------------
* сдача (`kyoku : kyoku`)
* позиция (`position : wind`)
* ход (`turn : integer`)
* дора (`dora : tile`)
* очки (`score : string`)
* рука (`hand : tile`)
* набрал (`draw : tile`)
* сброс А (`discard_a : tile`)
* ответ А (`answer_a : string`)
* сброс В (`discard_b : tile`)
* ответ B (`answer_a : string`)
* сброс С (`discard_c : tile`)
* ответ C (`answer_a : string`)
* правильный ответ (`best_answer : abc`)

Особенности
-----------
* Номер не является авто-инкрементным полем, его надо каждый раз вводить вручную.

Методы
------
* `Exercise getExercise(int $exercise_id)`
* `integer getExerciseCount(boolean $includeHidden)`
* `[# => Exercise ] getExerciseList(int $offset, int $limit, boolean $includeHidden)` --- сортировка по возрастанию номера.
* `integer getExerciseNextId()`
* `void deleteExercise(int $exercise_id)`
* `void setExercise(Exercise $exercise)`
