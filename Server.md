## Технологии
* [TypeScript@4.1.3](https://www.typescriptlang.org/) Язык разработки
* [Nest.js@7.5.1](https://nestjs.com/) Фреймворк разработки
* [Jest@26.6.3](https://jestjs.io/) Фреймворк тестирования

## Запуск локально
Установка зависимостей `npm i`

Запуск приложения `npm start`

Приложение поднимается на 3000 порту для http и на 3001 для ws.

## Запуск на проде
Есть Dockerfile, Нужно также расшарить 3000 порт для http и 3001 для ws.

`sudo docker build -t music . && sudo docker run -p 5001:3001 -p 5000:3000 -d --name music music`.



