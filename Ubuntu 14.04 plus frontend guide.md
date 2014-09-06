# Nodejs

Устанавливаем [nodejs](http://nodejs.org/) и менеджер пакетов [npm](https://www.npmjs.org/)

```bash
sudo apt-get install nodejs nodejs-legacy npm
```

## Npm пакеты

Устанваливаем необходимые пакеты с флагом `-g`, глобально.
После этого любой из этих пакетов мы сможем использовать в терминале, как обычную команду.

```bash
sudo npm install -g bower jshint jscs csscomb gulp npm-check-updates
```

# Ruby

Устанавливаем Ruby:

```bash
sudo apt-get install ruby ruby-compass
```

Устанавливаем gem'ы:

```bash
sudo gem install compass sass scss-lint
```