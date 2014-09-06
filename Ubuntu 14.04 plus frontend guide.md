# LAMP

[Wikipedia](https://ru.wikipedia.org/wiki/LAMP):

> LAMP — акроним, обозначающий набор (комплекс) серверного программного обеспечения, широко используемый во Всемирной паутине. LAMP назван по первым буквам входящих в его состав компонентов:
>
> * Linux — операционная система Linux;
> * Apache — веб-сервер;
> * MariaDB / MySQL — СУБД;
> * PHP — язык программирования, используемый для создания веб-приложений (помимо PHP могут подразумеваться другие языки, такие как Perl и Python).

Если Вы до этого использовали Windows, то, скорее всего локальные веб-серверы обслуживал Denwer. Теперь же мы установим все, как на настоящих серверах.

## Apache

Устанавливаем Apache 2:

```bash
sudo apt-get install apache2
```

Проверяем, что Apache установился, зайдя в браузере по адресу [http://localhost](http://localhost).

Все веб-серверы будут лежать внутри папки `/var/www`, добавляем ее в закладки [Nautilus](http://help.ubuntu.ru/wiki/nautilus)(проводника) для быстрого доступа:

*Computer* -> *var* -> *www* -> нажимаем `Ctrl` + D

Теперь папка `/var/www` должна появиться во вкладке **Bookmarks**, между **Devices** и **Network**.

### .htaccess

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

### mod_rewrite

Включим модуль рерайтов, без него работает редкий сайт:

```bash
sudo a2enmod rewrite && sudo service apache2 restart```

## MySql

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

## PHP

### PHP install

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

### mod_dir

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