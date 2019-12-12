# Бэкенд для Laravel 

## Установка

1. Инсталим бэкенд `composer require vkiranananda/backend`
2. Для установки модулей и миграций наберите `php artisan backend:install`
3. Добавляем в filesystems новый диск, он необходим для загрузки файлов, если вам это нужно
```
'uploads' => [
            'driver' => 'local',
            'root' => public_path().'/uploads',
            'visibility' => 'public',
        ],
```
4. В файле `backend/routes.php` можно временно отключить `'middleware' => ['auth.basic']` . После того как добавите первого пользователя нужно включить  авторизацию обратно. 

### Сборка админки

В файл webpack.mix.js добавляем код

```
mix.webpackConfig({
    devtool: "nosources-source-map"
});

mix.js('vendor/vkiranananda/backend/resources/js/backend.js', 'public/backend/js/admin.js').version();

mix.sass('vendor/vkiranananda/backend/resources/sass/backend.scss', 'public/backend/css/backend.css').options({
      processCssUrls: false
   }).version();
```

Устанавливаем зависимости.

`yarn add jquery popper.js bootstrap vue-trumbowyg lodash.clonedeep lodash.size vue vuex vue-multiselect vue-the-mask vue2-datepicker vuedraggable fecha @primer/octicons octicons`

### Расширенный редактор TinyMCE
Для того что бы работал редактор в записях нужно становить tinymce, например так: `npm install tinymce   tinymce-i18n` и скопировать их в `public/backend/tinymce`, локализацию в каталог `public/backend/tinymce/langs`. Версия на которой тестировалось tinymce-5.1.1


Остальное после :).