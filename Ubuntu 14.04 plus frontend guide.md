## PhpMyAdmin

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