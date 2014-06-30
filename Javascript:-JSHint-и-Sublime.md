Предполагается, что на машние стоит Nodejs.

### Устанавливаем JSHint

Набираем в консоли:
```bash
npm install -g jshint
```

### Устанавливаем плагин для Sublime

Под Linux нужно установить:

* `JSHint`
* `JSHint Gutter`

Под Windows нужно установить только один:

* `JSHint Gutter`

### Редактируем настройки плагина

`Preferences` -> `Package Settings` -> `JSHint Gutter` -> `Set plugin options`

Здесь можно поставить проверку "на лету" и т.д., например:

```json
{
  // Simply using `node` without specifying a path sometimes doesn't work :(
  // https://github.com/victorporof/Sublime-JSHint#oh-noez-command-not-found
  // http://nodejs.org/#download
  "node_path": "/usr/bin/nodejs",

  // Automatically lint on edit (Sublime Text 3 only).
  "lint_on_edit": true,

  // Automatically lint when a file is loaded.
  "lint_on_load": true,

  // No edit duration before re-linting.
  "lint_on_edit_timeout": 1,

  // Automatically lint when a file is saved.
  "lint_on_save": true,

  // Highlight problematic regions when selected.
  "highlight_selected_regions": true
}
```

### Редактируем правила проверки

`Preferences` -> `Package Settings` -> `JSHint Gutter` -> `Set linting preferences`

Здесь редактируются общие правила для плагина. Копию этого файла можно разместить в корне любого проекта, тогда он "затрет" настройки плагина. Например, в проекте tv.tveda.ru в корне лежит соответствующий файл `.jshintrc`, в котором указано, что js пишется там не браузерный, а серверный, что немного меняет правила проверки. Для каждого проекта может быть свой `.jshintrc`, однако мы будем использовать по-умолчанию вот этот: [.jshintrc](https://github.com/mrpavlikov/kelnik-foundation/blob/master/.jshintrc), так что копируйте его содержание себе в настройки.

### Работа с плагином

Теперь при сохранении файла (а может быть и на открытии и редактировании, если выбраны соответствующие настройки) плагин будет подсвечивать строчки с ошибками. При нажатии на проблемную область внизу в статус баре будет показана ошибка. В любой момент времени можно запустить проверку самостоятельно сочетаним клавиш `ctrl` + `shift` + `j`. Тогда ошибки будут дополнительно выведенны в дополнительном окне.



