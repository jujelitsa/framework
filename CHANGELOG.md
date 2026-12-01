# Changelog

В этом файле ведется учет изменений проекта

Формат основан на [стандарте формата CHANGELOG](https://keepachangelog.com/en/1.0.0/),
и придерживается [правил версионирования](https://semver.org/spec/v2.0.0.html).

## [ [0.5.0](https://github.com/jujelitsa/framework/releases/tag/0.5.0) ] - 01.12.2026

- Реализовано:
  - Интерфейс кеширования
  - Интерфейс публикации событий
- Изменено:
  - Формирование имен events в контроллере

## [ [0.4.0](https://github.com/jujelitsa/framework/releases/tag/0.4.0) ] - 03.08.2026

- Реализовано:
  - Правило валидации по регулярным выражениям
  - Правило валидации email адреса
  - Правила валидации на максимальную и минимальную длинны строки
  - UserRepositoryInterface с методом для поиска пользователя в бд
  - Правило Exist
  - Правило datetime
  - Добавлен метод setAttribute в ServerRequest
- Изменено:
  - Добавлена возможность обработки or/and в условии where в QueryBuilder
  - Добавлена возможность фильтровать данные через OR
- Исправлено:
  - Проверка существования записи при изменении
  - Порядок выполнения миделвееров

## [ [0.3.1](https://github.com/jujelitsa/framework/releases/tag/0.3.1) ] - 04.05.2026

- Реализовано:
  - Авторизация по токену
- Исправлено:
  - BuildQuery в DataBaseResourceWriter

## [ [0.3.0](https://github.com/jujelitsa/framework/releases/tag/0.3.0) ] - 27.04.2026

- Реализовано:
  - Объект Resource, который выполняет сборку маршрутизации для ресурса
  - Метод регистрации ресурса addResource
  - Интерфес ResourceWriterInterface для работы с состоянием ресурса
  - Объект для работы с состоянием ресурса базы данных mariadb по контракту ResourceWriterInterface для контроллеров v2
  - Контракт DataBaseConnectionInterface для работы с базой данных
  - Объект соединения с базой данных mariadb по контракту DataBaseConnectionInterface для контроллеров v2
  - Контракт QueryBuilderInterface билдера запросов
  - Интерфейс FormRequestInterface формы валидации тела запроса
  - Класс Validate для валидации полей
  - Правила валидации string, integer, float, boolean, unique
  - Контракт ResourceDataFilterInterface для получения массива ресурсов в соответсвии с ограничениями фильтрации
  - Объект создания объекта формы из запроса по контракту FormRequestFactoryInterface
  - Объект динамической формы FormRequest
  - Валидация типов данных введенных параметров на уровне HTTPRouterInterface

## [ [0.2.3](https://github.com/jujelitsa/framework/releases/tag/0.2.3) ] - 12.02.2026

- Изменено:
  - Способ получение API_AUTH_KEY в миделвеере XApiKeyMiddleware
- Исправлено:
  - Приоритет разрешения зависимостей в DI
  - DebugStorage, ConfigStorage и исключения распределены по соответствующим директориям

## [ [0.2.2](https://github.com/jujelitsa/framework/releases/tag/0.2.2) ] - 06.02.2026

- Реализовано:
  - Класс ConfigStorage
- Исправлено:
  - Метод parsedBody в ServerRequest

## [ [0.2.1](https://github.com/jujelitsa/framework/releases/tag/0.2.1) ] - 25.01.2026

- Исправлено:
  - Ошибка в X-API-KEY авторизации

## [ [0.2.0](https://github.com/jujelitsa/framework/releases/tag/0.2.0) ] - 25.01.2026

- Реализовано:
  - X-API-KEY авторизация
- Исправлено:
  - Опечатка json ошибки
  - Обработка статуса запроса в HTTPKernel
  - Обработка путсого тела ответа в HTTPKernel
  - Страница ошибки http

## [ [0.1.1](https://github.com/jujelitsa/framework/releases/tag/0.1.1) ] - 22.01.2026

- Исправлено:
  - Неймспейсы классов

## [ [0.1.0](https://github.com/jujelitsa/framework/releases/tag/0.1.0) ] - 22.01.2026

- Реализовано:
  - Перенесен в пакет основной функционал фреймворка
  - Файл README.md
  - Файл composer.json
  - Файл .gitignore
   