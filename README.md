# n8n on Railway

This repository allows you to deploy an instance of [n8n](https://n8n.io/) v2.41.6 on Railway using Docker. The image is `n8nio/n8n:2.41.6` from Docker Hub. `docker.n8n.io` is not used: anonymous manifest requests there return 429.

## 🚀 Deploy

1. Clone this repository to your Railway account.
2. Railway will automatically detect the `Dockerfile`.
3. Create a persistent volume at `/home/node/.n8n` to store workflows and credentials.
4. Add the following environment variables in Railway:

```env
# Basic
N8N_EDITOR_BASE_URL=https://<your-domain>.up.railway.app
WEBHOOK_URL=https://<your-domain>.up.railway.app
N8N_PROTOCOL=https
PORT=5678
N8N_ENCRYPTION_KEY=<your-static-encryption-key>
```

> 🌐 `WEBHOOK_URL` ensures public webhook URLs do not default to localhost:5678.


> ⚠️ Not all environment variables are mandatory if using SQLite temporarily.  
> ℹ️ The variables `NODE_VERSION=26.7.0` and `NODE_ENV=production` are already defined in the `Dockerfile`. The image brings its own Node 26.7.0; `NODE_VERSION` records that version and does not install another one.
> 🔐 `N8N_ENCRYPTION_KEY` is required if you want to migrate credentials between instances.

> ✅ This configuration has been validated as functional on Railway with the official `n8n` image.  
> The Railway service settings (dashboard) hold the Dockerfile builder, the health check (`/`, 300 s) and the start command (`n8n start`). There is no config file in this repository.  

> ℹ️ Replace `<your-domain>` with your Railway domain.


## 🧪 Additional Variables (optional)

- `N8N_EXECUTIONS_MODE=queue`
- `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true`

> 🧱 These variables are already defined in the Dockerfile and do not need to be redefined in Railway.

The Dockerfile also sets `N8N_PROXY_HOPS=1`. Railway is one reverse proxy. n8n ignores `N8N_TRUST_PROXY`; without `N8N_PROXY_HOPS`, requests that carry `X-Forwarded-For` fail rate limiting with `ERR_ERL_UNEXPECTED_X_FORWARDED_FOR`.

## 🐍 Python Support

This n8n instance includes support for Python code execution through Pyodide. The following variables are configured in the Dockerfile for Python compatibility:

- `NODE_FUNCTION_ALLOW_BUILTIN=crypto` - Enables crypto module for security features

> ⚠️ Python execution is in beta and may have limitations. Ensure proper permissions for the `node_modules/pyodide` directory.

## 📦 Persistence

A persistent volume should be mounted at `/home/node/.n8n` to ensure data is preserved between deployments. The size of the volume depends on your specific needs.


## 📥 Import Workflows

To migrate workflows from another `n8n` instance:  
1. Export the workflows as `.json` files from the UI.  
2. Import them into the new instance also through the `n8n` UI.

## 🗄️ PostgreSQL Configuration (optional)

If you prefer using PostgreSQL instead of the default SQLite setup, add the following environment variables to your Railway project:

```env
DB_TYPE=postgresdb
DB_POSTGRESDB_HOST=your-postgres-host
DB_POSTGRESDB_PORT=5432
DB_POSTGRESDB_DATABASE=n8n
DB_POSTGRESDB_USER=your-db-user
DB_POSTGRESDB_PASSWORD=your-db-password
```

> 🔐 Make sure your PostgreSQL instance is properly secured and accessible from your Railway deployment.

> 🗑️ If you're using PostgreSQL, you can skip mounting the volume at `/home/node/.n8n`, as database persistence will be handled by your PostgreSQL instance.

## 🛠 Credits

- Inspired by [@louisjimenezp](https://github.com/louisjimenezp)'s Render setup:  
  https://github.com/louisjimenezp/n8n-render-blueprint

- Based on the official Docker image for `n8n`:  
https://hub.docker.com/r/n8nio/n8n
