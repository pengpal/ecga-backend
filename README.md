<div align="center">

<img src="icon.svg" alt="" width="112">

# E-CGA backend

The API for [E-CGA](https://github.com/pengpal/ecga-frontend), a student project from 2021 that helps nurses assess the health of older patients.

`Node.js` `Express` `MySQL` `Joi` `bcrypt`

[Frontend](https://github.com/pengpal/ecga-frontend) · [Version 2](https://github.com/pengpal/ecga-v2-backend)

</div>

> This is a student project and is not meant for real medical use.

## Quick start

You need Node.js 16 and MySQL.

```sh
git clone https://github.com/pengpal/ecga-backend.git
cd ecga-backend
npm ci
MYSQL_HOST=127.0.0.1 node src/index.js
```

The server runs at `http://localhost:3000`. Set the MySQL user, password and database name in `src/configs/pg.config.js`.

## How it works

Each resource has a route, a Joi schema and a controller. The schema checks the input before the controller touches the database, and the queries are plain SQL inside a transaction:

```js
await conn.beginTransaction();
try {
  // queries
  await conn.commit();
} catch (err) {
  await conn.rollback();
} finally {
  conn.release();
}
```

Logging in creates a random 100-character token and saves it in the `login_system` table. The `isLoggedIn` middleware looks the token up to find the nurse, and logging out deletes it.

```
src/
├── routes/        paths
├── schema/        Joi rules
├── controllers/   SQL queries
├── middlewares/   request log and login check
└── configs/       MySQL connection
```

## Endpoints

Every path starts with `/api`. After logging in, send the token as `Authorization: Bearer <token>`.

| Path | What it covers |
| --- | --- |
| `/login` | Log in, log out and get the current nurse |
| `/nurse` | Register nurses and update their profile |
| `/users` | Add, edit, list and delete patients |
| `/result` | Save and read assessment scores |
| `/ans` | Save and read the answers behind each score |

## Known issues

- The repo has no database schema file, so you need to create the tables yourself: `nurse`, `users`, `form_result`, `form_ans` and `login_system`. The queries in `src/controllers` show which columns they use.
- Logging in a second time without logging out returns no token.

## Team

[@pengpal](https://github.com/pengpal), [@chayanpx](https://github.com/chayanpx), [@Pando5](https://github.com/Pando5), [@fordntp](https://github.com/fordntp)

<br>

<a href="https://github.com/pengpal#gh-light-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/ecga-backend-light.svg" alt="Back to pengpal's profile"></a>
<a href="https://github.com/pengpal#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/ecga-backend-dark.svg" alt="Back to pengpal's profile"></a>
