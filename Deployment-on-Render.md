# Notes about Production (Render)
- You will need to create a Render Webservice (Encapsulates Frontend & API) and include DATABASE_URL environment variable with the external URL to your Render PostgreSQL Database
- You will need to create a Render PostgreSQL Database and import the migration.sql & seed.sql files
- See this documentation for further info: [Render Deloy Next App as Node Server](https://render.com/docs/deploy-nextjs-app)