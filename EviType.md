Подсистема для задания _типов_. Изначально под типом понимался перечислимый тип (enum), затем добавились операции по построению новых типов из имеющихся, затем расширился круг примитивных типов, а вместе с тем и их применение.

Главным свойством системы типов является возможность ассоциировать с типом сколько угодно _экспортов_ (алгоритм преобразования значения во что-либо другое, например, строку) и _импортов_ (алгоритм получения значения из чего-либо, например, строки). Пара из экспорта и импорта, композиция которых в любом порядке даёт тождественное преобразование, называется _представлением_.

Название системы включает в себя `E` для `enum` и `vi` для `viewable`, т.е. обладающий представлением.

Сценарии использования
======================

Enum
----
Определение типа:
```php
// Ручная сборка.
use Ob_Ivan\EviType\Type\Enum;
$windType = new Enum\Type(new Enum\Options(['east', 'south', 'west', 'north']));
$windType->export('Russian', function (Enum\Internal $internal, Enum\Options $options) {
    switch ($options[$internal->getPrimitive()]) {
        case 'east' : return 'восток';
        case 'south': return 'юг';
        case 'west' : return 'запад';
        case 'north': return 'север';
    }
};
$windType->import('Russian', function ($presentation, Enum\Options $options) {
    switch ($presentation) {
        case 'восток': return new Enum\Internal(0);
        case 'юг'    : return new Enum\Internal(1);
        case 'запад' : return new Enum\Internal(2);
        case 'север' : return new Enum\Internal(3);
    }
};

// Сокращённая запись с использованием сервиса-фасада.
$service = new Ob_Ivan\EviType\TypeService();
$windType = $service->enum(['east', 'south', 'west', 'north']);
$windType->view('Russian', $windType->dictionary(['восток', 'юг', 'запад', 'север']));

// Если требуется представление со сложным алгоритмом, его можно задать вручную.
$windType->export['TileName'] = function (Enum\Internal $internal) {
    return ($internal->getPrimitive() + 1) . 'z';
};
$windType->import['TileName'] = function ($presentation, Enum\Options $options) {
    if (preg_match('/^(\d)z$/', $presentation, $matches)) {
        $number = $matches[1];
        if ($number >= 1 && $number <= 4) {
            $primitive = $number - 1;
            return new Enum\Internal($primitive);
        }
    }
};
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

Product, Record
---------------
Определение типа:
```php
$service = new Ob_Ivan\EviType\TypeService();
$kyokuType = $service->record([
    'wind' => $windType,
    'game' => $service->enum([1, 2, 3, 4]),
]);
$kyokuType->export('English', function (Product\Internal $internal, Product\Options $options) {
    return $internal['wind']->toEnglish() . '-' . $internal['game']->toDefault();
});
$kyokuType->import('English', function ($presentation, Product\Options $options) {
    if (preg_match('/^(\w+)-(\d)$/', $presentation, $matches)) {
        return new Product\Internal([
            'wind' => $options['wind']->fromEnglish($matches[1]),
            'game' => $options['game']->fromDefault($matches[2]),
        ]);
    }
});
```

Sequence
--------
```php
$service = new Ob_Ivan\EviType\TypeService();
$sentenceType = $service->sequence($service['string']);
$sentenceType->export('whitespace', function (Sequence\Internal $internal, Sequence\Options $options) {
    $words = [];
    foreach ($internal as $word) {
        $words[] = $word;
    }
    return implode(' ', $words);
});
$sentenceType->import('whitespace', function ($presentation, Sequence\Options $options) {
    $values = [];
    foreach (explode(' ', $presentation) as $word) {
        $values[] = $options->getType()->fromAny($word);
    }
    return new Internal($values);
});
```

Union
-----
Определение типа:
```php
$service = new Ob_Ivan\EviType\TypeService();
$digitType = $service->union([
    'even' => $service->enum([0, 2, 4, 6, 8]),
    'odd'  => $service->enum([1, 3, 5, 7, 9]),
]);
$digitType->export('english', function (Union\Internal $internal, Union\Options $options) {
    switch (intval($internal->getValue()->getDefault()) {
        case 0: return 'zero';
        case 1: return 'one';
        case 2: return 'two';
        case 3: return 'three';
        case 4: return 'four';
        case 5: return 'five';
        case 6: return 'six';
        case 7: return 'seven';
        case 8: return 'eight';
        case 9: return 'nine';
    }
});
$digitType->import('english', function ($presentation, Union\Options $options) {
    $number = null;
    switch ($presentation) {
        case 'zero' : $number = 0;
        case 'one'  : $number = 1;
        case 'two'  : $number = 2;
        case 'three': $number = 3;
        case 'four' : $number = 4;
        case 'five' : $number = 5;
        case 'six'  : $number = 6;
        case 'seven': $number = 7;
        case 'eight': $number = 8;
        case 'nine' : $number = 9;
    }
    if (! is_null($number)) {
        if ($number % 2) {
            $name = 'even';
        } else {
            $name = 'odd';
        }
        return new Union\Internal($name, $options[$name]->from('default', $number));
    }
});
$digitType->export('EVENodd', function (Union\Internal $internal, Union\Options $options) {
    if ($internal->getName() === 'even') {
        return strtoupper($internal->getValue()->toEnglish());
    }
    return $internal->getValue()->toEnglish();
});
```

Интерфейсы
==========
Стандартные сценарии использования: вызовы только встроенных классов и их методов.

Определение собственных экспортов, импортов, представлений.

Определение собственных сортов типов.