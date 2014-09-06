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
sudo a2enmod rewrite && sudo service apache2 restart
```