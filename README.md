# HW 64.1: Passport Authorization in Express

Express сервер на Node.js з інтеграцією Passport для авторизації користувачів через локальну стратегію email/password та збереженням стану авторизації через express-session.

## Технології

- Node.js
- Express.js
- Passport
- passport-local
- express-session
- cookie-parser
- PUG
- EJS
- npm

## Встановлення

```bash
npm install
```

## Запуск

```bash
npm start
```

Або:

```bash
node app.js
```

Сервер запускається на порту `3000`.

## Passport Auth

Для авторизації використовується Passport local strategy.

Користувачі зберігаються в пам'яті сервера, без бази даних.

Сесії налаштовані через `express-session`.

Cookie сесії має параметри:

```js
{
  httpOnly: true,
  secure: false,
  maxAge: 24 * 60 * 60 * 1000
}
```

`secure: false` використовується для локальної перевірки на `http://localhost:3000`. Для HTTPS у production можна використовувати `secure: true`.

## Маршрути Passport

### POST /passport-auth/register

Реєструє користувача за email та password.

```bash
curl -X POST http://localhost:3000/passport-auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"anna@example.com","password":"12345"}'
```

Відповідь:

```text
User registered successfully with Passport.
```

### POST /passport-auth/login

Авторизує користувача через Passport local strategy та створює сесію.

```bash
curl -c session.txt -X POST http://localhost:3000/passport-auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"anna@example.com","password":"12345"}'
```

Відповідь:

```text
Login successful. Hello, anna@example.com
```

### GET /protected

Захищений маршрут. Доступний тільки для авторизованого користувача з валідною сесією.

```bash
curl -b session.txt http://localhost:3000/protected
```

Відповідь:

```text
Protected route. You are logged in as anna@example.com
```

Якщо користувач не авторизований:

```text
Access denied. Please log in.
```

### GET /passport-auth/protected

Додатковий захищений маршрут через Passport routes.

```bash
curl -b session.txt http://localhost:3000/passport-auth/protected
```

Відповідь:

```text
Protected route. You are logged in as anna@example.com
```

### POST /passport-auth/logout

Завершує сесію користувача.

```bash
curl -b session.txt -X POST http://localhost:3000/passport-auth/logout
```

Відповідь:

```text
Logged out successfully.
```

## Збережені попередні можливості

Проект також зберігає функціональність попередніх домашніх завдань.

### Static files and favicon

Статичні файли знаходяться в папці:

```text
public/
```

Favicon:

```text
public/favicon.ico
```

### Theme cookies

#### GET /theme

```bash
curl http://localhost:3000/theme
```

Відповідь:

```text
Current theme: light
```

#### POST /theme

```bash
curl -X POST http://localhost:3000/theme \
  -H "Content-Type: application/json" \
  -d '{"theme":"dark"}'
```

Відповідь:

```text
Theme saved: dark
```

### JWT routes from previous homework

#### POST /auth/register

```bash
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"anna","password":"12345"}'
```

#### POST /auth/login

```bash
curl -i -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"anna","password":"12345"}'
```

#### GET /auth/profile

```bash
curl -b cookies.txt http://localhost:3000/auth/profile
```

## PUG та EJS сторінки

### PUG

- `GET /users`
- `GET /users/:userId`

### EJS

- `GET /articles`
- `GET /articles/:articleId`

## Інші маршрути

### GET /

```text
Get root route
```

### POST /users

Потребує заголовок `Authorization` і поля `username`, `password`.

```text
Post users route
```

### PUT /users/:userId

```text
Put user by Id route: {userId}
```

### DELETE /users/:userId

```text
Delete user by Id route: {userId}
```

### POST /articles

Потребує заголовок `x-article-access: allowed`.

```text
Post articles route
```

### PUT /articles/:articleId

```text
Put article by Id route: {articleId}
```

### DELETE /articles/:articleId

```text
Delete article by Id route: {articleId}
```

## Структура проекту

```text
hw_64/
├── app.js
├── config/
│   └── passport.js
├── controllers/
│   ├── passportAuthController.js
│   ├── authController.js
│   ├── themeController.js
│   ├── usersController.js
│   └── articlesController.js
├── middlewares/
│   ├── protectedMiddleware.js
│   ├── jwtMiddleware.js
│   └── errorMiddleware.js
├── routes/
│   ├── passportAuthRoutes.js
│   ├── authRoutes.js
│   ├── themeRoutes.js
│   ├── usersRoutes.js
│   └── articlesRoutes.js
├── views/
│   ├── users/
│   └── articles/
└── public/
    ├── favicon.ico
    └── css/
```

## Архітектура

Проект використовує MVC-структуру:

- `config/passport.js` містить налаштування Passport local strategy, serializeUser та deserializeUser.
- `controllers/` містить логіку обробки запитів.
- `routes/` містить маршрути.
- `middlewares/` містить middleware для перевірки авторизації.
- `app.js` підключає Express, sessions, Passport, routes та запускає сервер.