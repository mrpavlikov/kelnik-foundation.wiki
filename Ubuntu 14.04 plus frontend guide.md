# Post install

Положим, что у нас на руках свежеустановленная Ubuntu 14.04.

## Tilda

Tilda — терминал, доступный в любой момент времени по горячей клавише.

### Terminal

Открываем стандартный терминал с помощью сочетания клавиш:

`ctrl` + `alt` + `t`

Меняем цвет терминала:

*Edit* -> *Profile Preferences* -> *Colors*

Убираем галку с *Use colors from system theme*, ставим *Green on Black*

### Tilda install

Устанавливаем:

```bash
sudo apt-get install tilda
```
Ищем в Dash: нажимаем клавишу `Super`, пишем `Tilda`, запускаем

> **Главное меню (Dash)**
>
> Меню в котором можно воспользоваться поиском как по локальным (установленные приложения, файлы и папки, музыка), так и по удалённым (доступные для установки приложения, видео на YouTube).

### Tilda setup

В настройках меняем:

1. Ставим галку на *Start Tilda hidden*
2. Во вкладке *Appearance* ставим height 30% и width 100%
3. В *Extras* включаем прозрачность: *Enable Transparency*
4. Там же устанавливаем уровень прозрачности на свой вкус *Level of Transparency*
5. Во вкладке *Сolors* ставим тему *Green on Black*

Теперь по хоткею `F1` на любом рабочем столе будет открываться терминал

### Tilda autorun

Ищем в *Dash* приложение *Startup Applications*, жмем `Add`, указываем:

| Поле     | Значение |
|----------|----------|
| Name:    | Tilda    |
| Command: | tilda    |

## Restircted extras

[help.ubuntu.ru](http://help.ubuntu.ru/manual/%D0%B4%D0%BE%D0%BF%D0%BE%D0%BB%D0%BD%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D0%BE%D0%B5_%D0%BF%D0%BE)

> К сожалению, в Ubuntu по умолчанию не входят библиотеки поддержки многих популярных форматов мультимедиа-файлов, а так же некоторые другие нужные программы, например, flash-плагин для интернет-браузера и набор шрифтов Microsoft. Поэтому всё это необходимо ставить дополнительно из репозиториев.

```bash
sudo apt-get install ubuntu-restricted-extras
```

## Unity Tweak Tool

По умолчанию Ubuntu поставляется окружением рабочего стола [Unity](http://help.ubuntu.ru/wiki/unity).
Будем ориентироваться на него. Установим твикер:

```
sudo apt-get install unity-tweak-tool
```

Запускаем, правим

* *Launcher* -> *Search*: ускоряем поиск приложений убирая галки с
    * *Search online sources*
    * *Show "More Suggestion"*
    * *Enable search of your files*
* *Switcher* -> убираем *Display "Show Desktop" icon* из `alt` + `tab`

## System update

Обновляем систему

```
sudo apt-get update && sudo apt-get upgrade
```

## Workspaces

Включаем дополнительные рабочие столы: в *Dash* вводим `appearance`, во вкладке Behavior отмечаем галку *Enable workspaces*.

Теперь можно переключать рабочий стол по сочетанию клавиш:

`Ctrl` + `Alt` + `Стрелка`

Перетащить окно между рабочими столами можно с помощью:

`Ctrl` + `Alt` + `Shift` + `Стрелка`

Посмотреть остальные хоткеи можно зажав клавишу `Super`.

Я, например, организую рабочие столы так

1. Браузеры
2. Редактор
3. Терминалы
4. Почта и прочее

## Software

Скачиваем и устанавливаем следующие программы:

* [Skype](http://www.skype.com/ru/download-skype/skype-for-computer/) : Ubuntu 12.04 multiarch
* [Google Chrome](https://www.google.com/chrome/browser/) : 64 bit .deb (For Debian/Ubuntu)
* [Sublime Text 3](http://www.sublimetext.com/3) : Ubuntu 64 bit