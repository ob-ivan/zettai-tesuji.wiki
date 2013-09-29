Доступ к данным осуществляется через сервис модели `Ob_Ivan\Model\Service`, в котором регистрируются сущности из неймспейса `Zettai\Entity`.

Сущности:
* Задача ([[Exercise Entity]])
* Тема (Theme)

Тема (Theme)
============
В качестве рекордов используются значения типа `theme` из системы типов.

Атрибуты
--------
* номер (`theme_id : int, PK`) --- не автоинкремент!
* заголовок (`title : text`)
* скрытие на сайте (`is_hidden : boolean`)
* вступление (`intro : text`)
* начало диапазона задач (`min_exercise_id : int`)
* конец диапазона задач (`max_exercise_id : int`)
* доля задач, которую надо решить, чтобы считаться продвинутым игроком, выраженная в процентах (`advanced_percent : double`)
* доля задач, которую надо решить, чтобы считаться средним игроком, выраженная в процентах (`intermediate_percent : double`)

Методы сущности
---------------
* `Theme __construct(Ob_Ivan\Model\Service $service, TypeInterface $type)`
* `void delete(int $theme_id)`
* `Value get(int $theme_id)`
* `[int => Value] getList(int $offset, int $limit, boolean $includeHidden = false)`
* `int getNewId()`
* `int getNextId(int $theme_id)`
* `int getPrevId(int $theme_id)`
* `void set(Value $theme)`
