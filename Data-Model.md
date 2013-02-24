Доступ к данным осуществляется через один класс: `Zettai\Model`.

Задача (Mondai)
===============
Класс рекорда: `Zettai\Mondai`.

Атрибуты
--------
* номер (`mondai_id : int, PK`)
* заголовок (`title : varchar`)
* скрытие на сайте (`is_hidden : boolean`)
* содержимое (`content : text`) --- контейнер для полей условия.

Поля условия
------------
* сдача (`kyoku : kyoku`)
* позиция (`jikaze : kaze`)
* ход (`junme : integer`)
* дора (`dora : pai`)
* очки (`mochiten : string`)
* рука (`tehai : pai`)
* набрал (`tsumo : pai`)
* сброс А (`kiri_a : pai`)
* сброс В (`kiri_b : pai`)
* сброс С (`kiri_c : pai`)

Особенности
-----------
* Номер не является авто-инкрементным полем, его надо каждый раз вводить вручную.
* На данный момент задачи не имеют ответов.

Методы
------
* `Mondai getMondai(int $mondai_id)`
* `integer getMondaiCount(boolean $includeHidden)`
* `[# => Mondai] getMondaiList(int $offset, int $limit, boolean $includeHidden)` --- сортировка по возрастанию номера.
* `integer getMondaiNextId()`
* `void deleteMondai(int $mondai_id)`
* `void setMondai(Mondai $mondai)`
