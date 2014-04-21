Разрешение зависимостей и подгрузка скриптов производится через [RequireJS](http://requirejs.org/)

***

Установка вручную:

`bower install --save requirejs`

***


Подключение на странице:

`<script src="/js/vendor/requirejs/require.min.js" data-main="js/config"></script>`

_require.min.js не поставляется в bower версии пакета, для пережатия данного файла используется задание Gulp_

Больше на странице подключать ничего не нужно, ни app.js ни main.js, ни других скриптов. Данная строчка загружает require.js, а сразу следом - [config.js](https://github.com/mrpavlikov/kelnik-foundation/blob/master/src/js/config.js), в котором указан список зависимостей плагинов и их местонахождение.

После этого загружается [app.js](https://github.com/mrpavlikov/kelnik-foundation/blob/master/src/js/app.js), в котором в нашем случае указаны зависимости jQuery и Foundation. После загрузки этих библиотек (и их зависимостей, Foundation, например, зависит от Modernizr) будет выполняться код, находящийся в factory: