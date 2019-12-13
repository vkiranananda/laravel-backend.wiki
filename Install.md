# Бэкенд для Laravel 

## Установка

1. Инсталим бэкенд `composer require vkiranananda/backend`
2. Для установки модулей и миграций наберите `php artisan backend:install`, там будут оставшиеся инструкции.
3. Для работы модуля Options добавьте алиас `'Option' => Backend\Option\Facades\OptionFacade::class,` в `config/app.php`



### Расширенный редактор TinyMCE
Установить можно так `npm install tinymce tinymce-i18n` и скопировать их в `public/backend/tinymce`, локализацию в каталог `public/backend/tinymce/langs`. 

Подключаем его в файле `backend/resources/views/layouts/admin.blade.php`.

```
<script src="/backend/tinymce/tinymce.min.js"></script>
```

В поле, где нужно использовать редактор, указать `type="mce"`

Версия на которой тестировалось tinymce-5.1.1 . 