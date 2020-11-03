Базовый контроллер от которого наследуется все модули.


### Переменные 
**Основной конфиг**  по умолчанию config
```
protected $configPath = false;
```

**Конфиг полей** по умолчанию fields
```
protected $fieldsPath = false;
```


### Функции списка

**Кнопки вверху страницы** (создать, клон) 

`urlPostfix` - добавочный URL для ссылок.
Функция возвращает массив доступных кнопок. 

```
protected function indexListMenu($urlPostfix = '')
```

Пример

```
[
    'label' => 'Моя кнопка',
    'url' => '/my-url/' . $urlPostfix,
     // Тип кнопка как в бутстрап
    'btn-type' => 'primary'
]
```
**Кнопка создать**
```
protected function indexMenuCreateButton($urlPostfix)
```

**Кнопка клон**
```
protected function listSortableButton($urlPostfix)
```