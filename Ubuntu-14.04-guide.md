# Restircted extras

sudo apt-get install ubuntu-restricted-extras

# Unity Tweak Tool

sudo apt-get install unity-tweak-tool

Launcher -> Search

Убираем галки с Search online sources, Show "More Suggestion", Enable search of your files

Switcher -> убираем `Display "Show Desktop" icon`

# Устанавливаем Tilda:

Открываем терминал ctrl + alt + t

Меняем цвет терминала:

Edit -> Profile Preferences -> Colors -> Убираем галку с "Use colors from system theme" -> Ставим Green on Black

$ sudo apt-get install tilda

Запускаем и настраеваем: ищем в Dash, `Super`, пишем `Tilda`.
В настройках меняем:

1. Ставим галку на `Start Tilda hidden`
2. Во вкладке `Appearance` ставим heisudo apt-get install mysql-server php5-mysqlght 30% и width 100%
3. В Extras включаем прозрачность `Enable Transparency` и устанавливаем уровень прозрачности на свой вкус `Level of Transparency`
4. Во вкладке colors ставим тему `Green on Black`

Теперь по хоткею `F1` на любом рабочем столе будет открываться терминал

Добавляем в автозапуск

dash -> startup -> add 

name: tilda
command: tilda

# Обновляем систему

sudo apt-get update && sudo apt-get upgrade

# Включаем рабочие столы

В dash (клавиша `Super`) вводим `appearance`, во вкладке Behavior отмечаем галку `Enable workspaces`

Теперь можно переключать рабочий стол по сочетанию клавиш `Ctrl` + `Alt` + `Стрелка`
Перетащить окно между рабочими столами можно с помощью `Ctrl` + `Alt` + `Shift` + `Стрелка`

Посмотреть остальные хоткеи можно зажав клавишу `Super`

# Скачиваем программы

Skype: http://www.skype.com/ru/download-skype/skype-for-computer/ -> Ubuntu 12.04 multiarch
Google Chrome: https://www.google.com/chrome/browser/ ->  64 bit .deb (For Debian/Ubuntu)
Sublime: http://www.sublimetext.com/3 -> Ubuntu 64 bit

# Устанавливаем Apache

sudo apt-get install apache2

Добавляем в "Проводник" папку /var/www/

Computer -> var -> www -> `Ctrl` + D

# Устанавливаем Mysql

sudo apt-get install mysql-server php5-mysql
Вводим root'овый пароль для базы

sudo mysql_install_db

sudo mysql_secure_installation
вводим пароль, который указали при установке
на вопрос Change the root password отвечаем n
на остальные вопросы отвечаем по умолчанию (то, что выделено большой буквой)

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

# Устанавливаем php

sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt php5-curl php5-gd

koste@koste-work:~$ php -v
PHP 5.5.9-1ubuntu4.3 (cli) (built: Jul  7 2014 16:36:58) 
Copyright (c) 1997-2014 The PHP Group
Zend Engine v2.5.0, Copyright (c) 1998-2014 Zend Technologies
    with Zend OPcache v7.0.3, Copyright (c) 1999-2014, by Zend Technologies

sudo gedit /etc/apache2/mods-enabled/dir.conf

<IfModule mod_dir.c>
	DirectoryIndex index.php index.html
</IfModule>

sudo gedit /etc/apache2/apache2.conf

<Directory /var/www/>
	Options Indexes FollowSymLinks
	AllowOverride None
	Require all granted
</Directory>

AllowOverride All

sudo a2enmod rewrite

sudo service apache2 restart

# phpmyadmin

sudo apt-get install phpmyadmin

sudo service apache2 restart

добавляем в конец 

Include /etc/phpmyadmin/apache.conf

sudo service apache2 restart

http://localhost/phpmyadmin


# Устанавливаем права

sudo adduser <username> www-data; sudo chgrp -R www-data /var/www; sudo chmod -R g+rw /var/www; find /var/www -type d -print0 | sudo xargs -0 chmod g+s

logout - login

# Устанавливаем nodejs & npm

sudo apt-get install nodejs nodejs-legacy npm

# Устанваливаем глобально необходимые пакеты

sudo npm install -g bower jshint jscs csscomb gulp

# Устанавливаем ruby и ruby gems

sudo apt-get install ruby ruby-compass && sudo gem install compass sass scss-lint

# Устанавливаем git

sudo apt-get install git

# Генерируем ssh ключ

ssh-keygen -t rsa -C "your@email.com"

Enter file in which to save the key (/home/koste/.ssh/id_rsa): 
жмем enter

Enter passphrase (empty for no passphrase)
Указываем passphrase для разблокировки ключа


## Регистриуем ключ

На GitHub / GitLab/ Bitbucket

koste@koste-work:/var/www$ cat ~/.ssh/id_rsa.pub 

git config --global user.email "you@example.com"
git config --global user.name "Your Name"


# Проверяем git

cd /var/www
git clone git@github.com:mrpavlikov/kelnik-foundation.git kelnik-foundation
cd kelnik-foundation 
npm install

sudo chown <username>:<username> tmp

# Создаем virtual host

cd /etc/apache2/sites-available/
sudo cp 000-default.conf foundation.local.conf
sudo gedit foundation.local.conf

<VirtualHost *:80>
	ServerName foundation.local
	ServerAlias www.foundation.local

	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/kelnik-foundation/www

	ErrorLog ${APACHE_LOG_DIR}/foundation.local-error.log
	CustomLog ${APACHE_LOG_DIR}/foundation.local-access.log combined
</VirtualHost>

sudo a2ensite foundation.local.conf

sudo service apache2 restart

sudo gedit /etc/hosts
127.0.0.1	foundation.local
127.0.0.1	www.foundation.local

http://foundation.local/example.html

# Установка Sublime

Preferences -> Setings -> User

```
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

Создаем папку под проекты

mkdir ~/Projects

Open Folder /var/www/kelnik-foundation

Save Project As сохраняем в Projects

Устанавливаем Package Manager (https://sublime.wbond.net/installation)

ctrl + `~`

```
import urllib.request,os,hashlib; h = '7183a2d3e96f11eeadd761d777e62404' + 'e330c659d4bb41d3bdf022e94cab3cd0'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); by = urllib.request.urlopen( 'http://sublime.wbond.net/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); print('Error validating download (got %s instead of %s), please try manual install' % (dh, h)) if dh != h else open(os.path.join( ipp, pf), 'wb' ).write(by)
```

Устанавливаем плагины

`ctrl` + `shift` + `p` install package

### emmet

### alignment

### DocBlockr

### javascriptnext -es6 syntax
Открываем js файл, View -> Syntax -> Open all with current extension as -> javascriptnext -es6 syntax -> javascript next

### less

### handlebars

### syntax highlightning for sass

не sass а именно этот

### csscomb

### sublimlinter

Tools -> SublimeLinter -> Lint Mode -> Background / Save

### sublimelinter-jshint
### sublimelinter-jscs
### sublimelinter-contrib-scss-lint

### sidebarenhancements
### markdown preview

# Установка Photoshop

## wine && winetricks

Устанавливаем версию 1.7

sudo add-apt-repository ppa:ubuntu-wine/ppa
sudo apt-get update
sudo apt-get install wine1.7 winetricks

rm -rf ~/.wine
WINEARCH=win32 WINEPREFIX=~/.wine winecfg

выбираем windows 7, жмем ok

winetricks gdiplus atmlib ie6 msxml3 msxml6 vcrun2005sp1 vcrun2008 fontsmooth-rgb


* https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04
* http://www.krizna.com/ubuntu/install-phpmyadmin-ubuntu-14-04/
* http://askubuntu.com/questions/19898/whats-the-simplest-way-to-edit-and-add-files-to-var-www
* http://www.enqlu.com/2014/03/how-to-install-latest-version-wine-on-ubuntu-14-04-or-linux-mint-17-via-ppa.html



