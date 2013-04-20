Подсистема для задания _типов_. Изначально под типом понимался перечислимый тип (enum), затем добавились операции по построению новых типов из имеющихся, затем расширился круг примитивных типов, а вместе с тем и их применение.

Главным свойством системы типов является возможность ассоциировать с типом сколько угодно _экспортов_ (алгоритм преобразования значения во что-либо другое, например, строку) и _импортов_ (алгоритм получения значения из чего-либо, например, строки). Пара из экспорта и импорта, композиция которых в любом порядке даёт тождественное преобразование, называется _представлением_.

Название системы включает в себя `E` для `enum` и `vi` для `viewable`, т.е. обладающий представлением.

Сценарии использования
======================

Enum
----
Определение типа:
```php
$service = new Ob_Ivan\EviType\TypeService();
$windType = $service->enum(['east', 'south', 'west', 'north']);
$windType->export('Russian', function ($internal) {
    switch($internal) {
        case 'east' : return 'восток';
        case 'south': return 'юг';
        case 'west' : return 'запад';
        case 'north': return 'север';
    }
});
$windType->import('Eng', function ($presentation) {
    switch ($presentation) {
        case 'e': return 'east';
        case 's': return 'south';
        case 'w': return 'west';
        case 'n': return 'north';
    }
});
```

Использование в коде:
```php
$east = $windType->east;
$wind = $windType->from($windName);
if ($wind === $east) {
    print 'You are the dealer.';
}
```

Использование в шаблоне:
```twig
<ul>
    {% for wind in windType %}
        <li>{{ wind.toRussian }}</li>
    {% endfor %}
</ul>
```

Record
------
Определение типа:
```php
$service = new Ob_Ivan\EviType\TypeService();
$kyokuType = $service->record([
    'wind' => $windType,
    'game' => $service->enum([1, 2, 3, 4]),
]);
$kyokuType->export('English', function ($internal) {
    return $internal['wind']->toEnglish() . '-' . $internal['game']->toDefault();
});
$kyokuType->import('English', function ($typeInfo, $presentation) {
    if (preg_match('/^(\w+)-(\d)$/', $presentation, $matches)) {
        return [
            'wind' => $typeInfo['wind']->fromEnglish($matches[1]),
            'game' => $typeInfo['game']->fromDefault($matches[2]),
        ];
    }
});
```
