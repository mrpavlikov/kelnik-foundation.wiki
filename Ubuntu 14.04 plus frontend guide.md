# Содержание 

- [Ubuntu: установка](#ubuntu-установка)
- [1. Ubuntu: после установки](#1-ubuntu-после-установки)
  - [1.1 Tilda](#11-tilda)
    - [1.1.1 терминал](#111-терминал)
    - [1.1.2 установка](#112-установка)
    - [1.1.3 настройка](#113-настройка)
    - [1.1.4 автозапуск](#114-автозапуск)
  - [1.2 Restircted extras](#12-restircted-extras)
  - [1.3 Unity Tweak Tool](#13-unity-tweak-tool)
  - [1.4 System update](#14-system-update)
  - [1.5 Workspaces: рабочие столы](#15-workspaces-рабочие-столы)
  - [1.6 Software](#16-software)
- [2. LAMP](#2-lamp)
  - [2.1 Apache](#21-apache)
    - [2.1.1 .htaccess](#211-htaccess)
    - [2.1.2 mod_rewrite](#212-mod_rewrite)
  - [2.2 MySql](#22-mysql)
  - [2.3 PHP](#23-php)
    - [2.3.1 установка](#231-установка)
    - [2.3.2 mod_dir](#232-mod_dir)
  - [2.4 PhpMyAdmin](#24-phpmyadmin)
  - [2.5 права](#25-права)
- [3. Nodejs](#3-nodejs)
  - [3.1 Npm пакеты](#31-npm-пакеты)
- [4. Ruby](#4-ruby)
- [5. Git](#5-git)
  - [5.1 SSH ключ](#51-ssh-ключ)
  - [5.2 Git clone](#52-git-clone)
- [6. Virtual host](#6-virtual-host)
  - [6.1 создание конфига](#61-создание-конфига)
  - [6.2 включение](#62-включение)
  - [6.3 /etc/hosts](#63-etchosts)
- [7. Sublime Text 3](#7-sublime-text-3)
  - [7.1 настройки](#71-настройки)
  - [7.2 проекты](#72-проекты)
  - [7.3 package manager](#73-package-manager)
  - [7.4 плагины](#74-плагины)
    - [7.4.1 alignment](#741-alignment)
    - [7.4.2 javascript next](#742-javascript-next)
    - [7.4.3 SublimeLinter](#743-sublimelinter)
- [8. Photoshop](#8-photoshop)
  - [8.1 Wine](#81-wine)
  - [8.2 Winetricks](#82-winetricks)
    - [8.2.1 Photoshop: установка](#821-photoshop-установка)
- [9. Sources](#9-sources)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Ubuntu: установка#

Ubutnu можно поставить единственной системой или параллельно с Windows. Если Вы
хотите иметь обе системы и Windows еще не стоит, его стоит установить первым,
иначе он затрет загрузчик Ubuntu.

Скачиваем [Ubuntu](http://www.ubuntu.com/download/desktop), режем DVD (можно флешку, но DVD надежнее),
грузимся с него и устанавливаем. Чтобы установить Ubuntu совместо с Windows выбираем
*Install Ubuntu alongisde Windows*. Если вы хотите разбить диск самостоятельно, например
Windows стоит на ssd, а на hdd Вы хотите поставить Ubuntu, то можно выбрать пункт something else и
следовать [инструкции](https://sites.google.com/site/easylinuxtipsproject/partitioning) с пункта 7.

# 1. Ubuntu: после установки

## 1.1 Tilda

Tilda — терминал, доступный в любой момент времени по горячей клавише.
Ее удобно для сиюминутных действий (действия с git и т.д.),
а какой-нибудь gulp или compass можно запустить в обычном терминале.

### 1.1.1 терминал

Открываем стандартный терминал с помощью сочетания клавиш:

`ctrl` + `alt` + `t`

Меняем цвет терминала:

*Edit* -> *Profile Preferences* -> *Colors*

Убираем галку с *Use colors from system theme*, ставим *Green on Black*

### 1.1.2 установка

Устанавливаем:

```bash
sudo apt-get install tilda
```
Ищем в Dash: нажимаем клавишу `Super`, пишем `Tilda`, запускаем

> **Главное меню (Dash)**
>
> Меню в котором можно воспользоваться поиском как по локальным (установленные приложения, файлы и папки, музыка), так и по удалённым (доступные для установки приложения, видео на YouTube).

![dash](https://cloud.githubusercontent.com/assets/6112323/4177896/f4cf1b70-3666-11e4-9e49-c653fce01f60.png)

### 1.1.3 настройка

В настройках меняем:

1. Ставим галку на *Start Tilda hidden*
2. Во вкладке *Appearance* ставим height 30% и width 100%
3. В *Extras* включаем прозрачность: *Enable Transparency*
4. Там же устанавливаем уровень прозрачности на свой вкус *Level of Transparency*
5. Во вкладке *Сolors* ставим тему *Green on Black*

Теперь по хоткею `F1` на любом рабочем столе будет открываться терминал

### 1.1.4 автозапуск

Ищем в *Dash* приложение *Startup Applications*, жмем `Add`, указываем:

| Поле     | Значение |
|----------|----------|
| Name:    | Tilda    |
| Command: | tilda    |

## 1.2 Restircted extras

[help.ubuntu.ru](http://help.ubuntu.ru/manual/%D0%B4%D0%BE%D0%BF%D0%BE%D0%BB%D0%BD%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D0%BE%D0%B5_%D0%BF%D0%BE):

> К сожалению, в Ubuntu по умолчанию не входят библиотеки поддержки многих популярных форматов мультимедиа-файлов, а так же некоторые другие нужные программы, например, flash-плагин для интернет-браузера и набор шрифтов Microsoft. Поэтому всё это необходимо ставить дополнительно из репозиториев.

```bash
sudo apt-get install ubuntu-restricted-extras
```

## 1.3 Unity Tweak Tool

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

## 1.4 System update

Обновляем систему

```
sudo apt-get update && sudo apt-get upgrade
```

## 1.5 Workspaces: рабочие столы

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

## 1.6 Software

Скачиваем и устанавливаем следующие программы:

* [Skype](http://www.skype.com/ru/download-skype/skype-for-computer/) : Ubuntu 12.04 multiarch
* [Google Chrome](https://www.google.com/chrome/browser/) : 64 bit .deb (For Debian/Ubuntu)
* [Sublime Text 3](http://www.sublimetext.com/3) : Ubuntu 64 bit

# 2. LAMP

[Wikipedia](https://ru.wikipedia.org/wiki/LAMP):

> LAMP — акроним, обозначающий набор (комплекс) серверного программного обеспечения, широко используемый во Всемирной паутине. LAMP назван по первым буквам входящих в его состав компонентов:
>
> * Linux — операционная система Linux;
> * Apache — веб-сервер;
> * MariaDB / MySQL — СУБД;
> * PHP — язык программирования, используемый для создания веб-приложений (помимо PHP могут подразумеваться другие языки, такие как Perl и Python).

Если Вы до этого использовали Windows, то, скорее всего локальные веб-серверы обслуживал Denwer. Теперь же мы установим все, как на настоящих серверах.

## 2.1 Apache

Устанавливаем Apache 2:

```bash
sudo apt-get install apache2
```

Проверяем, что Apache установился, зайдя в браузере по адресу [http://localhost](http://localhost).

![localhost](https://cloud.githubusercontent.com/assets/6112323/4177897/f4edc1b0-3666-11e4-8a7e-630acba7749a.png)

Все веб-серверы будут лежать внутри папки `/var/www`, добавляем ее в закладки [Nautilus](http://help.ubuntu.ru/wiki/nautilus) (проводника) для быстрого доступа:

*Computer* -> *var* -> *www* -> нажимаем `Ctrl` + D

Теперь папка `/var/www` должна появиться во вкладке **Bookmarks**, между **Devices** и **Network**.

![favorites](https://cloud.githubusercontent.com/assets/6112323/4177898/f4f86c1e-3666-11e4-8864-df3e25df72f1.png)

### 2.1.1 .htaccess

По умолчанию файлы **.htaccess** отключены, включим их отредактировав конфигурационный сервер Apache:

```bash
sudo gedit /etc/apache2/apache2.conf
```

Ищем в нем настройки папки */var/www*:

```
<Directory /var/www/>
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
```

Заменим в ней директиву *AllowOverride*:

```
AllowOverride All
```

После изменения любых настроек в конфиге Apache его нужно перезапустить, чтобы изменения вступили в силу:

```bash
sudo service apache2 restart
```

### 2.1.2 mod_rewrite

Включим модуль рерайтов, без него работает редкий сайт:

```bash
sudo a2enmod rewrite && sudo service apache2 restart
```

## 2.2 MySql

Устанавливаем mysql. В процессе установки Вас попросят ввести root'овый пароль для базы.

```bash
sudo apt-get install mysql-server php5-mysql
```

Создаем структуру базы данных:

```bash
sudo mysql_install_db
```

Удаляем default'ные настройки:

```bash
sudo mysql_secure_installation
```

Сначала вводим пароль, который указали при установке, на вопрос *Change the root password* отвечаем **n**, на остальные вопросы отвечаем по умолчанию (то, что выделено большой буквой).

Проверяем установку, вводим три команды (первая попросит пароль от базы данных):

```bash
mysql -uroot -p
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
+--------------------+
3 rows in set (0.00 sec)

exit
```

## 2.3 PHP

### 2.3.1 установка

```
sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt php5-curl php5-gd
```

Проверяем, что php установился:

```bash
php -v
PHP 5.5.9-1ubuntu4.3 (cli) (built: Jul  7 2014 16:36:58)
Copyright (c) 1997-2014 The PHP Group
Zend Engine v2.5.0, Copyright (c) 1998-2014 Zend Technologies
    with Zend OPcache v7.0.3, Copyright (c) 1999-2014, by Zend Technologies
```

### 2.3.2 mod_dir

Подкорректируем настройки Apache, чтобы по умолчанию открывался файл index.php, а не index.html.
Для этого откроем конфигурационный файл модуля *Dir* веб-сервера Apache в текстовом редакторе:

```bash
sudo gedit /etc/apache2/mods-enabled/dir.conf
```

Заменим в нем список индексных файлов, удалив ненужные:

```
<IfModule mod_dir.c>
	DirectoryIndex index.php index.html
</IfModule>
```

Сохраняем и перезапускаем Apache:

```bash
sudo service apache2 restart
```

## 2.4 PhpMyAdmin

Устанавливаем phpmyadmin. В процессе установки потребуется root'овый пароль от базы данных,
а также нужно будет ввести пароль для нового пользователя БД *phpmyadmin*.

```bash
sudo apt-get install phpmyadmin
```

Открываем настройки Apache:

```bash
sudo gedit /etc/apache2/apache2.conf
```

Добавляем в конец строчку

```
Include /etc/phpmyadmin/apache.conf
```

Перезапускаем apache:

```bash
sudo service apache2 restart
```

Проверяем, что phpmyadmin работает, зайдя в браузере по адресу:

[http://localhost/phpmyadmin](http://localhost/phpmyadmin)

В качестве логина следует вводить `phpmyadmin`, пароль Вы задавали в процессе установки.
Заходить под пользователем `root` не рекоммендуется.


## 2.5 права

В Ubuntu веб-сервер Apache работает от пользователя www-data (группа www-data).
Мы добавляем Вашего пользователя в эту же группу, а также ставим на */var/www* по умолчанию группу www-data.
Если этого не сделать, то когда Вы будете создавать файлы в этой папке, они будут создаваться от группы <username> и у Apache не будет к ним доступа на запись.

Подробнее про команды:
* [chmod](https://ru.wikipedia.org/wiki/Chmod)
* [chown](https://ru.wikipedia.org/wiki/Chown)

В качестве `<username>` нужно указать имя своего пользователя:

```
sudo adduser <username> www-data; sudo chgrp -R www-data /var/www; sudo chmod -R g+rw /var/www; find /var/www -type d -print0 | sudo xargs -0 chmod g+s
```

Теперь нужно **перелогиниться**, чтобы добавление пользователя в группу www-data возымело силу.

# 3. Nodejs

Устанавливаем [nodejs](http://nodejs.org/) и менеджер пакетов [npm](https://www.npmjs.org/)

```bash
sudo apt-get install nodejs nodejs-legacy npm
```

## 3.1 Npm пакеты

Устанваливаем необходимые пакеты с флагом `-g`, глобально.
После этого любой из этих пакетов мы сможем использовать в терминале, как обычную команду.

```bash
sudo npm install -g bower jshint jscs csscomb gulp npm-check-updates
```

# 4. Ruby

Устанавливаем Ruby:

```bash
sudo apt-get install ruby ruby-compass
```

Устанавливаем gem'ы:

```bash
sudo gem install compass sass scss-lint
```

# 5. Git

Устанавливаем git:

```bash
sudo apt-get install git
```

Указываем свои email и имя:

```
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```

## 5.1 SSH ключ

Генерируем ssh ключ, указав в комментарии свой email:

```bash
ssh-keygen -t rsa -C "your@email.com"
```

Сохраняем в директории по умолчанию (жмем `enter`):

```
Enter file in which to save the key (/home/<username>/.ssh/id_rsa):
```

Указываем passphrase для разблокировки ключа.
Этот пароль нужно будет вводить один раз за сеанс работы с системой (т.е. после каждого логина).

```
Enter passphrase (empty for no passphrase)
```

Чтобы посмотреть ключ и скопировать его для добавления на Github / Gitlab / Bitbucket мы можем воспользоваться командой `cat`:

```bash
cat ~/.ssh/id_rsa.pub
```

## 5.2 Git clone

Проверяем, что git и ключ работают:

```bash
cd /var/www
git clone git@github.com:mrpavlikov/kelnik-foundation.git kelnik-foundation
cd kelnik-foundation
npm install
```

Если *npm* в процессе установки начнет ругаться, что ему не хватает прав,
то скорее всего в домашней директории создалась папка **tmp** от пользователя *root*.
Исправляем запуском команды

```bash
sudo chown <username>:<username> ~/tmp
```

после чего заново запускаем

```bash
npm install
```

# 6. Virtual host

Например, в Denwer нужно создать в определенной папке новую директорию вида
*example.local*, и этот домен будет открываться в браузере локально. В Linux эта
процедура чуть сложнее.

Чуть раньше мы склонировали в папку */var/www/kelnik-foundation* репозиторий.
Положим, мы хотим, чтобы этот виртуальный хост имел имя **foundation.local**.

Первое, что нам нужно сделать — создать конфигурацию.
Впоследствии для каждого проекта (папки в */var/www/*) нужно будет делать свой
конфигурационный файл.

## 6.1 создание конфига

Зайдем в папку, в которой лежат все конфиги виртуальных хостов:

```bash
cd /etc/apache2/sites-available/
```

В этой папке есть шаблонный конфиг *000-default.conf*, скопируем его и назовем по имени домена,
по которому он будет открываться *foundation.local.conf*:

```bash
sudo cp 000-default.conf foundation.local.conf
```

**Важно**: у конфига всегда должно быть расширение `.conf`

Откроем вновь созданный файл в текстовом редакторе:

```bash
sudo gedit foundation.local.conf
```

* Удалим комментарии
* В качестве имени сервера укажем foundation.local
* Добавим параметр *ServerAlias*, чтобы проект открывался также по адресу *www.foundation.local*
* Укажем в качестве *DocumentRoot* (публичная часть) папку, в которую мы склонировали проект. Здесь следует обратить внимание на **www** на конце, публичная директория на уровень глубже папки проекта.
* Добавим префикс `foundation.local-` к именам файлов ErrorLog и CustomLog, чтобы логи для каждого проекта велись отдельно
* Для примера добавим переменную окружения, обозначающую, например, для Zend, что проект работает в режиме *разработки*, от этого параметра может зависеть вывод ошибок и т.д.

В итоге конфиг должен выглядеть примерно так:

```
<VirtualHost *:80>
    ServerName foundation.local
    ServerAlias www.foundation.local

    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/kelnik-foundation/www

    SetEnv APPLICATION_ENV "development"

    ErrorLog ${APACHE_LOG_DIR}/foundation.local-error.log
    CustomLog ${APACHE_LOG_DIR}/foundation.local-access.log combined
</VirtualHost>
```

## 6.2 включение

Мы добавили конфигурацию нового виртуального хоста. Создали мы его в папке
*sites-available*, что как бы намекает нам, что этот конфиг *доступен*, но не *включен*.
Каждый конфиг, который мы создаем, нужно включать:

```bash
sudo a2ensite foundation.local.conf
```

На заметку:

* В любой момент виртуальный хост можно выключить командой `a2dissite`, при этом его конфиг не сотрется.
* Выполнить команду `a2ensite` и прочие [команды Apache](https://help.ubuntu.com/14.04/serverguide/httpd.html) можно из любой папки. Кнопка `tab` совершит автодополнение в любом случае, так как система знает, где находятся конфигурационные файлы каждой такой команды.

Для вступления настроек в силу перезапускаем Apache:

```bash
sudo service apache2 restart
```

## 6.3 /etc/hosts

Последнее приготовление, нужно *рассказать* нашей системе, что адреса, указанные
для виртуального хоста должны открываться локально. Редактируем файл */etc/hosts*:

```bash
sudo gedit /etc/hosts
```

Добавим в конец строчки:

```
127.0.0.1   foundation.local
127.0.0.1   www.foundation.local
```

Готово! Проверяем, что все работает: [http://foundation.local/example.html](http://foundation.local/example.html)

# 7. Sublime Text 3

## 7.1 настройки

Открываем [Sublime Text 3](http://www.sublimetext.com/3) и правим настройки:

*Preferences* -> *Setings* -> *User*

```json
{
    "auto_find_in_selection": true,
    "default_line_ending": "unix",
    "ensure_newline_at_eof_on_save": true,
    "fallback_encoding": "Cyrillic (Windows 1251)",
    "highlight_modified_tabs": true,
    "ignored_packages":
    [
        "Vintage"
    ],
    "match_brackets_angle": true,
    "rulers":
    [
        80,
        120
    ],
    "show_encoding": true,
    "translate_tabs_to_spaces": true,
    "trim_trailing_white_space_on_save": true
}
```

## 7.2 проекты

Создаем папку под проекты

```bash
mkdir ~/Projects
```

Открыаем директорию *Open Folder* -> */var/www/kelnik-foundation* и сохраняем
*Save Project As* в папку Projects. Между проектами можно переключаться с помощью
комбинации клавиш `ctrl` + `alt` + `p`

## 7.3 package manager

Устанавливаем [Package Manager](https://sublime.wbond.net/installation):
открываем консоль Sublime с помощью `ctrl` + `~`, вставляем текст и жмем `enter`:

```
import urllib.request,os,hashlib; h = '7183a2d3e96f11eeadd761d777e62404' + 'e330c659d4bb41d3bdf022e94cab3cd0'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); by = urllib.request.urlopen( 'http://sublime.wbond.net/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); print('Error validating download (got %s instead of %s), please try manual install' % (dh, h)) if dh != h else open(os.path.join( ipp, pf), 'wb' ).write(by)
```

## 7.4 плагины

Открываем менеджер пакетов с помощью комбинации клавиш `ctrl` + `shift` + `p`,
ищем *install package*. Нам понадобятся:

* [Side​Bar​Enhancements](https://github.com/titoBouzout/SideBarEnhancements)
* [Emmet](https://github.com/sergeche/emmet-sublime)
* [Alignment](http://wbond.net/sublime_packages/alignment)
* [DocBlockr](https://github.com/spadgos/sublime-jsdocs)
* [Csscomb](https://github.com/csscomb/sublime-csscomb)
* [JavaScript Next](https://github.com/Benvie/JavaScriptNext.tmLanguage)
* [Less](https://github.com/danro/LESS-sublime)
* [Handlebars](https://github.com/daaain/Handlebars)
* [Syntax Highlighting for Sass](https://github.com/P233/Syntax-highlighting-for-Sass) именно его, не scss и не sass
* [SublimeLinter](http://www.sublimelinter.com/en/latest/)
* [Sublime​Linter-jshint](https://github.com/SublimeLinter/SublimeLinter-jshint)
* [Sublime​Linter-jscs](https://sublime.wbond.net/packages/SublimeLinter-jscs)
* [Sublime​Linter-contrib-scss-lint](https://github.com/attenzione/SublimeLinter-scss-lint)

### 7.4.1 alignment

Плагин для выравнивания строчек. По-умолчанию выравнивает по знаку `=`. Идем в настройки плагина и добаляем выравнивание по двоеточию:

*Preferences* -> *Package Settings* -> *Alignment* -> *Settings* -> *User*

```json
{
    "alignment_chars": ["=", ":"],
    "alignment_space_chars": ["=", ":"]
}
```

### 7.4.2 javascript next

Открываем любой js файл и ставим всем javascript файлам:

*View* -> *Syntax* -> *Open all with current extension as* -> *JavaScriptNext - ES6 Syntax* -> *JavaScript Next*

### 7.4.3 SublimeLinter

Выбираем режим работы линтера:

*Tools* -> *SublimeLinter* -> *Lint Mode* -> *Background / Save*

# 8. Photoshop

Как ни крутись, пока что без Photoshop'а пока не получается. На Ubuntu 14.04
установились следующие версии:

* Photoshop CS5 (копия с Windows с лицензией)
* Photoshop CS6 (trial)
* Photoshop CC (trial)

Так или иначе, для любой из данных версий сначала придется выполнить одни и те же
манипуляции.

## 8.1 Wine

Устанавливаем последнюю на данный момент ветку 1.7:

```bash
sudo add-apt-repository ppa:ubuntu-wine/ppa
sudo apt-get update
sudo apt-get install wine1.7 winetricks
```

Удаляем префикс:

```bash
rm -rf ~/.wine
```

Создаем новый 32битный:


```bash
WINEARCH=win32 WINEPREFIX=~/.wine winecfg
```

Выбираем windows 7, жмем ok.

## 8.2 Winetricks

Для установки-работы Photoshop понадобится установить следующие библиотеки:

```bash
winetricks gdiplus atmlib ie6 msxml3 msxml6 vcrun2005sp1 vcrun2008 fontsmooth-rgb
```

Некоторые пакеты, например ie6 и msxml3 приостановят инсталляцию и попросят
скачать определенный файл самостоятельно, после чего положить его в конкретную
папку. Браузер перейдет на url, а файловый менеджер откроет нужную папку автоматически.
Если же этого не случилось, то можно всю информацию посмотреть в сообщении консоли.
После того как нужный файл окажется в новой папке, перезапускаем команду (нажать стрелку вверх в консоли, enter).

### 8.2.1 Photoshop: установка

В зависимости от типа установки (перенос лицензии с Windows или новой) варианты дальнейших дествий могут
разниться. Можно запустить .exe инсталятор двойным кликом, как обычный файл, можно
перенести ключ из реестра Windows на Ubuntu вместе с самими файлами и точно так же запустить.

Сылки по теме:

* [Photoshop CS5](https://appdb.winehq.org/objectManager.php?sClass=version&iId=20158) копирование с Windows (howto)
* [Photoshop CS6](http://ajwebdesigner.in/blog/install-photoshop-cs6-on-linux-ubuntu-13-04/)
* [Photoshop CC](http://softhelp.org.ua/?p=5653)

# 9. Sources

* https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04
* http://www.krizna.com/ubuntu/install-phpmyadmin-ubuntu-14-04/
* http://askubuntu.com/questions/19898/whats-the-simplest-way-to-edit-and-add-files-to-var-www
* http://www.enqlu.com/2014/03/how-to-install-latest-version-wine-on-ubuntu-14-04-or-linux-mint-17-via-ppa.html
