# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

This is a Chinese luxury e-commerce platform (尚品网 / SHVNGPIN) — a monorepo under `vueproject/` with three sub-projects:

| Service | Path | Port | Purpose |
|---------|------|------|---------|
| **API** | `vueproject/api/` | 88 | Express.js REST backend |
| **Clientapp** | `vueproject/Clientapp/` | 8080 | Customer-facing Vue.js SPA |
| **Administration** | `vueproject/Administration/` | 8081 | Admin panel Vue.js SPA |

### Node.js Version

This project requires **Node.js 8** (`nvm use 8`). The codebase uses `node-sass@4.5.3` and `webpack@3.6` which are incompatible with modern Node.js versions. Always activate Node 8 before running any project commands:
```bash
export NVM_DIR="/home/ubuntu/.nvm" && . "$NVM_DIR/nvm.sh" && nvm use 8
```

### MySQL Setup

The API requires a MySQL database named `spw`. On first setup:
1. Start MySQL: `sudo mysqld --user=mysql --datadir=/var/lib/mysql &`
2. Fix auth: `sudo mysql -u root -e "ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY ''; FLUSH PRIVILEGES;"`
3. Import schema: `sudo mysql -u root -e "CREATE DATABASE IF NOT EXISTS spw CHARACTER SET utf8;" && sudo mysql -u root spw < vueproject/spw.sql`

MySQL 8 uses `caching_sha2_password` by default, but the `mysql` npm package (v2.x) only supports `mysql_native_password`. The `ALTER USER` step above is mandatory.

### Running Services

1. **Start MySQL** (if not running): `sudo mysqld --user=mysql --datadir=/var/lib/mysql &`
2. **Start API** (port 88 requires `cap_net_bind_service`):
   ```bash
   sudo setcap 'cap_net_bind_service=+ep' /home/ubuntu/.nvm/versions/node/v8.17.0/bin/node
   cd vueproject/api && node src/server.js &
   ```
3. **Start Clientapp**: `cd vueproject/Clientapp && npx webpack-dev-server --host 0.0.0.0 --port 8080 --hot --no-open &`
4. **Start Administration** (optional): `cd vueproject/Administration && npx webpack-dev-server --host 0.0.0.0 --port 8081 --hot --no-open &`

### Hardcoded IP Gotcha

The original codebase has hardcoded IPs (`10.3.136.7`, `10.3.136.214`) in `db.js`, `reqAjax.js`, and `Administration/package.json`. These have been changed to `localhost` for local dev. If these revert, the app won't connect to the database or API.

### Test Accounts

Seed data in `spw.sql` includes user `13100000000` / password `111111` and admin `DK` / password `123456`.

### No Lint/Test Infrastructure

This project has no ESLint, no automated tests, and no CI. The only way to verify changes is manual testing via the browser. The `npm test` scripts just echo an error message.
