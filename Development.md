## Полезная информация для разработки

### Работа с GitHub

#### Общие мысли

* Мы форкаем, а не работаем напрямую с оригиналом, чтобы не было страшно что-то сломать (GitHub не даёт возможности за бесплатно защитить main).
* Мы стараемся поддерживать [линейную историю](https://www.bitsnbites.eu/a-tidy-linear-git-history/) -- для этого нужно использовать rebase при разрешении конфликтов.
* Мы придерживаемся [trunk-based development](https://www.atlassian.com/continuous-delivery/continuous-integration/trunk-based-development).

#### Как работаем

1. Инициализация
    1. Заходим в https://github.com/Mstrutov/Desbordante → нажимаем fork
    2. Клонируем к себе на ПК, создаём новую ветку
        ```
        git clone https://github.com/<Ваш ник>/Desbordante
        git checkout -b <new_feature>
        ```
       (Дальше с кодом можно делать что угодно, оригинальный репозиторий не будет затронут.
       В любом случае, при попытке push в Mstrutov/Desbordante будет permission denied)

2. Настроить fetch. Git на ПК не знает, что работает с форком — надо ему дать ссылку на оригинал.
    ```
    git remote add upstream https://github.com/Mstrutov/Desbordante
    git remote -v
    ```
    Последней строчкой глазами проверили, что есть два внешних репозитория: оригинал (upstream) и форк (origin)

3. Подтянуть изменения, если некий Программист успел своевременно поменять код в Mstrutov/Desbordante/main
    ```
    git pull --rebase upstream main
    ```
    Под капотом происходит:
    ```
    git fetch upstream — узнать состояние upstream репы
    git checkout main — перейти в свой main
    git rebase upstream/main — ребазировать свой main на upstream/main
    ```
    Это нужно делать, чтобы поддерживать свой форк в синхронизации с оригиналом — иначе будут большие сложности с финальным добавлением алгоритма.

    Можно настроить rebase по умолчанию, тогда можно будет писать просто `git pull`:
    ```
    git config --global pull.rebase preserve
    ```
4. Рабочий цикл (коммит-пуш)
    ```
    ... do stuff ...
    git add <done stuff>
    git commit -m “Message about stuff”
    git push origin <new_feature>
    ```

5. Когда код собирается, работает и протестирован:
    1. Ещё раз подтянуть изменения, чтобы не было проблем при создании Pull Request (PR).
    2. Идти контрибьютить в оригинальный репо:
        ```
        Mstrutov/Desbordante 
        → Pull requests
        → Create pull request
        → compare across forks 
        → будем добавлять <ваш форк> - new_feature в Mstrutov/Desbordante - main.
        ```   
    3. Прохождение CI
    4. Код-ревью
    5. Rebase and merge
    
#### Оформление коммитов

Можно почитать [здесь](https://cbea.ms/git-commit/) о том, как и зачем оформлять.

Если вкратце, текстовое сообщение к коммиту должно выглядеть примерно так:
```
#<issue-number> [Issue headline | Your own short (<50 symbols) description]

[Long problem details description and the core ideas of your solution]
```

Где `issue-number` и `Issue headline` -- номер и описание таски, оформленной в GitHub.Issues.
Заметим, что, по сравнению со статьёй, у нас ссылка на таску выносится в начало первой строчки коммита.

Например,
```
#23 Set up logging via easylogging

- move out easylogging to lib directory
- refactor easylogging, gtest includes
- fix std::cout >> logging migration in fdmine
```

### Полезные ссылки

[Требования к оформлению бумаги (курсовой)](https://docs.google.com/document/d/1gk-jZAl6fiaRMbBbuSkie4oK0yUdj96O-NInKKfYjcQ/edit)

[Книжка по плюсам](https://coollib.net/b.usr/Skott_Meyers_Effektivnyiy_i_sovremennyiy_C%2B%2B.pdf)

### C++ style guide

По умолчанию нужно следовать [Google C++ style guide](https://google.github.io/styleguide/cppguide.html), за некоторыми исключениями.

Исключения из Google C++ style guide:
* Длина строки 100 символов;
* Разрешено использовать исключения (exceptions);
* Разрешены числовые встроенные типы (не только int, но и все остальные);
* Табы по 4 (влияет на форматированние `switch-case`, смотри `.clang-format`);
* Расширение у С++ файлов cpp (вместо cc);
* Разрешено `#pragma once` вместо стандартных include guards;
* Файлы именуются используя PascalCase;
* Наверняка много чего еще... _(WIP)_

### Комментарии по основным директориям.
Что может понадобиться:
* model -- структуры данных для базового представления таблицы
* util -- более узкие структуры данных, на которые опираются алгоритмы

Что понадобится с меньшей вероятностью:

* algorithms -- основная логика алгоритмов
* core -- тут лежит более низкоуровневая логика Pyro
* caching -- относится к Pyro, нигде не используется
* custom -- тут ре-реализуются штуки из стандартной библиотеки для корректного сравнения с джавой
* parser -- парсер .csv
* logging -- тут лежит взятый снаружи логгер, его не надо трогать

