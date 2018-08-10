## Коллекция \XF\Mvc\Entity\ArrayCollection

Класс `\TG\Core\Mvc\Entity\ArrayCollection` наследует возможности класса `\XF\Mvc\Entity\ArrayCollection`, но с добавлением магические методы `___get` `__set` `__isset`, что позволяет получать элементы из коллекции используя саму коллекцию как объект.
```php
$collection = new \TG\Core\Mvc\Entity\ArrayCollection([
    'elem1' => 0,
    'elem2' => 'value'
]);

// Как было возможно ранее.
$elem1 = $collection['elem1'];
$elem2 = $collection['elem2'];
// Как теперь можно сейчас.
$elem1 = $collection->elem1;
$elem2 = $collection->elem2;
```
Внимание! Данный способ работает только при условие, что коллекция была создана через `\TG\Core\Mvc\Entity\ArrayCollection`.