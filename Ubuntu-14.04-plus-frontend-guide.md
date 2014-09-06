## /var/www: устанавливаем права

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