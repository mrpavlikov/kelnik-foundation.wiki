# Ubuntu 14.04 + frontend

## Содержание

1. **[После установки](#%D0%9F%D0%BE%D1%81%D0%BB%D0%B5-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B8)**
    1. Tilda

## После установки

Положим, что у нас на руках свежеустановленная Ubuntu 14.04.

### Tilda

Tilda — терминал, доступный в любой момент времени по горячей клавише.

#### Стандартный терминал

Открываем стандартный терминал с помощью сочетания клавиш `ctrl` + `alt` + `t`

Меняем цвет терминала:

*Edit* -> *Profile Preferences* -> *Colors*

Убираем галку с *Use colors from system theme*, ставим *Green on Black*

#### Установка Tilda

```bash
sudo apt-get install tilda
```
Ищем в Dash: нажимаем клавишу `Super`, пишем `Tilda`, запускаем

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