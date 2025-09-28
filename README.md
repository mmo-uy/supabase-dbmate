
# Instructions for Adding Dbmate to a Self-Hosted Supabase Installation

This guide provides steps to integrate the `dbmate` service into a self-hosted Supabase setup and manage database migrations. It includes the necessary configuration for the `docker-compose.yml` file and useful commands for creating and applying migrations, as well as inspecting the database.

## Prerequisites

-   A self-hosted Supabase installation with Docker Compose.
-   Environment variables (`POSTGRES_PASSWORD`, `POSTGRES_PORT`, `POSTGRES_DB`, `POOLER_TENANT_ID`, `POOLER_PROXY_PORT_TRANSACTION`) configured in your `.env` file.
-   The `supavisor` service running and healthy.

## Step 1: Add Dbmate Service to `docker-compose.yml`

Add the following `dbmate` service configuration to your `docker-compose.yml` file, ensuring it integrates with your existing Supabase services.

```yaml
services:
  dbmate:
    container_name: supabase-dbmgr
    image: amacneil/dbmate
    working_dir: /dbmate
    volumes:
      - ./dbmate:/dbate:rw
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_PORT: ${POSTGRES_PORT}
      POSTGRES_DB: ${POSTGRES_DB}
      DATABASE_URL: postgres://supabase_admin.${POOLER_TENANT_ID}:${POSTGRES_PASSWORD}@supavisor:${POOLER_PROXY_PORT_TRANSACTION}/${POSTGRES_DB}?sslmode=disable
    depends_on:
      supavisor:
        condition: service_healthy
  ##### rest of supabase default services #####

```

### Explanation

-   **Image**: Uses the `amacneil/dbmate` Docker image for running `dbmate`.
-   **Volumes**: Mounts a local `./dbmate` directory to store migration files.
-   **Environment Variables**: Configures the database connection using Supabase's environment variables.
-   **Depends On**: Ensures the `supavisor` service is healthy before starting `dbmate`.

## Step 2: Create the Migrations Directory

Create a directory to store your migration files:

```bash
mkdir -p dbmate/migrations
```

## Step 3: Create and Apply Migrations

Use the following commands to create and apply database migrations.

### Create a New Migration

To create a new migration file with a timestamped name:

```bash
touch dbmate/migrations/$(date +"%Y%m%d%H%M%S")_create/update/xxx.sql
```

Replace `name` with a descriptive name for your migration (e.g., `create_users_table`).

Example migration file content (`dbmate/migrations/20250928123456_create_users_table.sql`):

```sql
-- migrate:up
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(255) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL
);

-- migrate:down
DROP TABLE users;
```

### Apply Migrations

To apply all pending migrations to the database:

```bash
docker compose run --rm dbmate --migrations-dir=/dbmate/migrations up
```

This command runs the `dbmate` container, applies migrations, and removes the container afterward.

## Useful Commands

Here are additional commands to interact with your Supabase database:

### List All Tables

To list all tables in the `postgres` database:

```bash
docker compose exec db psql -U postgres -d postgres -c "\dt"
```

### Query the `auth.users` Table

To view all records in the `auth.users` table (part of Supabase's authentication system):

```bash
docker compose exec db psql -U postgres -d postgres -c "SELECT * FROM auth.users;"
```

### Roll Back the Last Migration

To roll back the most recent migration:

```bash
docker compose run --rm dbmate --migrations-dir=/dbmate/migrations down
```

### Check Migration Status

To check the status of applied and pending migrations:

```bash
docker compose run --rm dbmate --migrations-dir=/dbmate/migrations status
```

## Notes

-   Ensure the `dbmate/migrations` directory is backed up, as it contains your migration history.
-   Always test migrations in a development environment before applying them to production.
-   If you encounter connection issues, verify that the `DATABASE_URL` environment variable is correctly configured and that `supavisor` is running.