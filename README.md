# E-CGA back end

The API for [E-CGA](https://github.com/pengpal/ECGA-front-end), a student project from 2021 that helps nurses assess the health of older patients. It uses Express and MySQL.

> This is a student project and is not meant for real medical use.

## Endpoints

Every path starts with `/api`. After logging in, send the token as `Authorization: Bearer <token>`.

| Path | What it covers |
| --- | --- |
| `/login` | Log in, log out and get the current nurse |
| `/nurse` | Register nurses and update their profile |
| `/users` | Add, edit, list and delete patients |
| `/result` | Save and read assessment scores |
| `/ans` | Save and read the answers behind each score |

Joi checks the input, and bcrypt hashes the passwords.

## Run it

You need Node.js 16 and MySQL.

```sh
git clone https://github.com/pengpal/ECGA-back-end.git
cd ECGA-back-end
npm ci
MYSQL_HOST=127.0.0.1 node src/index.js
```

The server runs at `http://localhost:3000`. Set the MySQL user, password and database name in `src/configs/pg.config.js`.

The repo has no database schema file, so you need to create the tables yourself: `nurse`, `users`, `form_result`, `form_ans` and `login_system`. The queries in `src/controllers` show which columns they use.
