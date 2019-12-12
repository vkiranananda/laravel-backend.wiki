# Бэкенд для Laravel 

## Установка

1. Инсталим бэкенд `composer require vkiranananda/backend`
2. Для установки модулей и миграций наберите `php artisan backend:install`, там будут оставшиеся инструкции.
3. В файле `backend/routes.php` можно временно отключить `'middleware' => ['auth.basic']` . После того как добавите первого пользователя нужно включить  авторизацию обратно. 

### Сборка админки

В файл webpack.mix.js добавляем код

```
mix.js('vendor/vkiranananda/backend/resources/js/backend.js', 'public/backend/js/admin.js').version();

mix.sass('vendor/vkiranananda/backend/resources/sass/backend.scss', 'public/backend/css/backend.css').options({
      processCssUrls: false
   }).version();
```

Устанавливаем зависимости.

`npm install jquery popper.js bootstrap trumbowyg vue-trumbowyg lodash.clonedeep lodash.size vue vuex vue-multiselect vue-the-mask vue2-datepicker vuedraggable fecha @primer/octicons octicons`

`npm run watch`

### Расширенный редактор TinyMCE
Установить можно так `npm install tinymce tinymce-i18n` и скопировать их в `public/backend/tinymce`, локализацию в каталог `public/backend/tinymce/langs`. 

Подключаем его в файле `backend/resources/views/layouts/admin.blade.php`.

```
<script src="/backend/tinymce/tinymce.min.js"></script>
```

В поле, где нужно использовать редактор, указать `type="mce"`

Версия на которой тестировалось tinymce-5.1.1 . 