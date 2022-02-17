# Бэкенд для Laravel 

## Установка

1. Инсталим бэкенд `composer require vkiranananda/backend`
2. Важно! Для того, что бы установка не затерла ваши миграции идет проверка на существование файла. Но миграция `2014_10_12_000000_create_users_table.php` уже есть по умолчанию. Миграция из `backend`, более расширена и желательно установить ее иначе при изменении/создании пользователя будет ошибка. Для того что бы этого не происходило, перед установкой просто удалите файл `database/migrations/2014_10_12_000000_create_users_table.php`. Если вы уже установили стандартные миграции laravel, то нужно обновить добавить поля из миграции бэкенда vendor/vkiranananda/backend/install/migrations/2014_10_12_000000_create_users_table.php. Если установка новая, проще откатить все миграции. 
3. Для установки модулей и миграций наберите `php artisan backend:install`, там будут оставшиеся инструкции.

Если что то пошло не так, то попробуйте заменить текущую версию на версию из git.
```
cd vendor/vkiranananda/
rm -rf backend 
git clone https://github.com/vkiranananda/laravel-backend.git -b current backend
```

### Расширенный редактор TinyMCE
Установить можно так `npm install tinymce tinymce-i18n` и скопировать их в `public/backend/tinymce`, локализацию в каталог `public/backend/tinymce/langs`. 

Подключаем его в файле `backend/resources/views/layouts/admin.blade.php`.

```
<script src="/backend/tinymce/tinymce.min.js"></script>
```

В поле, где нужно использовать редактор, указать `type="mce"`

Версия на которой тестировалось tinymce-5.1.1 . 