# MEVN Challenge

A full-stack **MySQL + Express + Vue** application built as a coding challenge.

- **Backend** — Node.js, TypeScript, Express, Sequelize (MySQL), JWT auth, Jest tests
- **Frontend** — Vue 3, Vite, vue-router, Axios, SweetAlert2 + Font Awesome

## Structure

```
server/    Express + Sequelize REST API (TypeScript, Jest + Supertest)
webapp/    Vue 3 + Vite SPA
docker-compose.yml
```

## Quick start (Docker)

```bash
docker-compose up --build -d
curl http://localhost:8080/    # should respond with "MEVN Challenge"
```

The site runs at `http://localhost:8080`.

## Manual setup

### 1. Database (MySQL)

```sql
CREATE DATABASE `mevn_challenge` CHARACTER SET utf8 COLLATE utf8_general_ci;
CREATE USER 'root'@'localhost' IDENTIFIED BY '';
GRANT ALL PRIVILEGES ON `mevn_challenge`.* TO 'root'@'localhost';
```

### 2. Server

```bash
cd server
npm install
npm run test    # Jest coverage
npm run dev     # start the API in watch mode
```

### 3. Webapp

```bash
cd webapp
npm install
npm run dev     # Vite dev server → http://localhost:5173
```

## Default credentials

On first run the server seeds an admin user:

```json
{ "user": "admin", "password": "admin" }
```

## Stack

| Layer    | Tech                                             |
| -------- | ------------------------------------------------ |
| Database | MySQL, Sequelize (+ sequelize-typescript)        |
| API      | Express, TypeScript, JWT, bcrypt, morgan, CORS   |
| Tests    | Jest, Supertest                                  |
| UI       | Vue 3, Vue Router, Axios, SweetAlert2, Font Awesome |

## Notes

- Change the default `admin` / `admin` credentials before running anywhere real.
- `docker-compose.yml` wires MySQL, the API and the webapp together.
