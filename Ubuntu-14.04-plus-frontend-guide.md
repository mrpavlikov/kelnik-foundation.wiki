# Git

Устанавливаем git:

```bash
sudo apt-get install git
```

Указываем свои email и имя:

```
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```

## SSH ключ

Генерируем ssh ключ, указав в комментарии свой email:

```bash
ssh-keygen -t rsa -C "your@email.com"
```

Сохраняем в директории по умолчанию (жмем `enter`): 

```
Enter file in which to save the key (/home/koste/.ssh/id_rsa):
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

## Git clone

Проверяем, что git и ключ работают:

```bash
cd /var/www
git clone git@github.com:mrpavlikov/kelnik-foundation.git kelnik-foundation
cd kelnik-foundation
npm install
```

Если *npm* в процессе установки начнет ругаться, что ему не хватает прав, 
то скорее всего в домашней директории создалась папка **tmp** от пользователя *root*.
Исправляем запуском команды `sudo chown <username>:<username> ~/tmp`, после чего заново запускаем `npm install`.