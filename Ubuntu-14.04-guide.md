<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Ubuntu 14.04 + frontend](#ubuntu-1404--frontend)
  - [Содержание](#содержание)
  - [после установки](#после-установки)
    - [Tilda](#tilda)
      - [Стандартный терминал](#стандартный-терминал)
      - [Установка Tilda](#установка-tilda)
      - [Настройка Tilda](#настройка-tilda)
      - [Автозапуск Tilda](#автозапуск-tilda)
- [Restircted extras](#restircted-extras)
- [Unity Tweak Tool](#unity-tweak-tool)
- [Устанавливаем Tilda:](#устанавливаем-tilda)
- [Обновляем систему](#обновляем-систему)
- [Включаем рабочие столы](#включаем-рабочие-столы)
- [Скачиваем программы](#скачиваем-программы)
- [Устанавливаем Apache](#устанавливаем-apache)
- [Устанавливаем Mysql](#устанавливаем-mysql)
- [Устанавливаем php](#устанавливаем-php)
- [phpmyadmin](#phpmyadmin)
- [Устанавливаем права](#устанавливаем-права)
- [Устанавливаем nodejs & npm](#устанавливаем-nodejs-&-npm)
- [Устанваливаем глобально необходимые пакеты](#устанваливаем-глобально-необходимые-пакеты)
- [Устанавливаем ruby и ruby gems](#устанавливаем-ruby-и-ruby-gems)
- [Устанавливаем git](#устанавливаем-git)
- [Генерируем ssh ключ](#генерируем-ssh-ключ)
  - [Регистриуем ключ](#регистриуем-ключ)
- [Проверяем git](#проверяем-git)
- [Создаем virtual host](#создаем-virtual-host)
- [Установка Sublime](#установка-sublime)
    - [emmet](#emmet)
    - [alignment](#alignment)
    - [DocBlockr](#docblockr)
    - [javascriptnext -es6 syntax](#javascriptnext--es6-syntax)
    - [less](#less)
    - [handlebars](#handlebars)
    - [syntax highlightning for sass](#syntax-highlightning-for-sass)
    - [csscomb](#csscomb)
    - [sublimlinter](#sublimlinter)
    - [sublimelinter-jshint](#sublimelinter-jshint)
    - [sublimelinter-jscs](#sublimelinter-jscs)
    - [sublimelinter-contrib-scss-lint](#sublimelinter-contrib-scss-lint)
    - [sidebarenhancements](#sidebarenhancements)
    - [markdown preview](#markdown-preview)
- [Установка Photoshop](#установка-photoshop)
  - [wine && winetricks](#wine-&&-winetricks)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## после установки

Положим, что у нас на руках свежеустановленная Ubuntu 14.04.

### Tilda

Tilda — терминал, доступный в любой момент времени по горячей клавише.

#### Стандартный терминал

Открываем стандартный терминал с помощью сочетания клавиш:

`ctrl` + `alt` + `t`

Меняем цвет терминала:

*Edit* -> *Profile Preferences* -> *Colors*

Убираем галку с *Use colors from system theme*, ставим *Green on Black*

#### Установка Tilda

```bash
sudo apt-get install tilda
```
Ищем в Dash: нажимаем клавишу `Super`, пишем `Tilda`, запускаем

> **Главное меню (Dash)**
> Меню в котором можно воспользоваться поиском как по локальным (установленные приложения, файлы и папки, музыка), так и по удалённым (доступные для установки приложения, видео на YouTube).

#### Настройка Tilda

В настройках меняем:

1. Ставим галку на *Start Tilda hidden*
2. Во вкладке *Appearance* ставим height 30% и width 100%
3. В *Extras* включаем прозрачность: *Enable Transparency*
4. Там же устанавливаем уровень прозрачности на свой вкус *Level of Transparency*
5. Во вкладке *Сolors* ставим тему *Green on Black*

Теперь по хоткею `F1` на любом рабочем столе будет открываться терминал

#### Автозапуск Tilda

Ищем в *Dash* приложение *Startup Applications*, жмем `Add`, указываем:

| Поле     | Значение |
|----------|----------|
| Name:    | Tilda    |
| Command: | tilda    |