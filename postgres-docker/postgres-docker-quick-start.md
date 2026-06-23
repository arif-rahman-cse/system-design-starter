# PostgreSQL in Docker — Quick Start Guide

---

## Step 1 — Pull the PostgreSQL Image

```bash
docker pull postgres:16
```

Verify the image was downloaded:

```bash
docker images | grep postgres
```

---

## Step 2 — Run the Container

```bash
docker run --name pg-dev \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=mydb \
  -p 5432:5432 \
  -d postgres:16
```

| Flag | Purpose |
|------|---------|
| `--name pg-dev` | Container name |
| `-e POSTGRES_USER` | Superuser username |
| `-e POSTGRES_PASSWORD` | Superuser password |
| `-e POSTGRES_DB` | Default database created on startup |
| `-p 5432:5432` | Map host port → container port |
| `-d` | Run in detached (background) mode |

Confirm the container is running:

```bash
docker ps
```

---

## Step 3 — Enter the Container

```bash
docker exec -it pg-dev bash
```

You are now inside the container shell (`root@<container-id>:/#`).

---

## Step 4 — Access the psql Terminal

```bash
# -U POSTGRES_USER_NAME -d POSTGRES_DB_NAME 
psql -U admin -d mydb     
```

You should see the prompt:

```
mydb=#
```

---

## Step 5 — Create and Connect to a New Database

```sql
-- Create a new database
CREATE DATABASE company_db;

-- Connect to it
\c company_db
```

Prompt changes to:

```
company_db=#
```

---

## Step 6 — Create a Table

```sql
CREATE TABLE departments (
    id      SERIAL PRIMARY KEY,
    name    VARCHAR(50)  NOT NULL,
    budget  NUMERIC(15,2) NOT NULL,
    region  VARCHAR(30) NOT NULL
);

INSERT INTO departments (name, budget, region) VALUES
    ('Engineering',            50000000.00, 'West'),
    ('Sales',                  30000000.00, 'East'),
    ('Marketing',              15000000.00, 'West'),
    ('Human Resources',         8000000.00, 'Central'),
    ('Finance',                12000000.00, 'East'),
    ('Operations',             20000000.00, 'Central'),
    ('Legal',                   6000000.00, 'East'),
    ('Customer Support',       10000000.00, 'West'),
    ('Research & Development', 35000000.00, 'West'),
    ('Product Management',      8000000.00, 'West'),
    ('Quality Assurance',       7000000.00, 'Central'),
    ('Data Science',           15000000.00, 'West'),
    ('IT Infrastructure',      12000000.00, 'Central'),
    ('Business Development',   10000000.00, 'East'),
    ('Public Relations',        5000000.00, 'East'),
    ('Supply Chain',            8000000.00, 'Central'),
    ('Administration',         4000000.00, 'Central'),
    ('Training & Development',  5000000.00, 'West'),
    ('Compliance',              3000000.00, 'East'),
    ('Security',                6000000.00, 'Central');
```

---

## Step 7 — Verify Your Work

```sql
-- List all databases
\l

-- List tables in current database
\dt

-- Describe the table structure
\d departments

-- Query the data
SELECT * FROM departments limit 10;

-- Row count
SELECT COUNT(*) FROM departments;
```

Exit psql and the container when done:

```sql
\q
```

```bash
exit
```

---

## Handy Container Management Commands

```bash
# Show all running containers
docker ps

# Show ALL containers (running + stopped)
docker ps -a

# Start an existing (stopped) container
docker start pg-dev

# Stop the container
docker stop pg-dev

# Remove the container (data is lost unless using a volume)
docker rm -f pg-dev

# View container logs
docker logs pg-dev
```

---

## Persist Data with a Volume (recommended)

Add `-v` to the run command to keep data after the container is removed:

```bash
docker run --name pg-dev \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=mydb \
  -p 5432:5432 \
  -v pg-dev-data:/var/lib/postgresql/data \
  -d postgres:16
```
