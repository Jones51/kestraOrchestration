# Data Orchestration with Kestra

## Business problem
Orders and products live in separate files. Analysis needs them joined and available to an application, without manual steps.

## Architecture
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/architecture-dark.png">
  <img alt="Flow: a PostgreSQL trigger starts Kestra, orders and products load into PostgreSQL in parallel, are joined with SQL and loaded into MongoDB." src="img/architecture.png" width="100%">
</picture>

## Stack
Kestra · PostgreSQL · MongoDB · SQL

## How it works
1. Downloads two public CSV files from Kestra's sample dataset in parallel.
2. Full refresh of the `orders` and `products` tables in PostgreSQL.
3. Joins both tables.
4. Replaces the `order_details` collection in MongoDB.
5. Clears `trigger_condition`, the table that starts the flow.

## How to run
1. Have Kestra, PostgreSQL (port 15432, user `pgadmin`) and MongoDB (port 27017, user `mongoadmin`) running locally, with Kestra in Docker.
2. Provide the secrets `POSTGRES_PASSWORD` and `MONGODB_PASSWORD` (in open-source Kestra: base64 environment variables `SECRET_POSTGRES_PASSWORD` and `SECRET_MONGODB_PASSWORD`).
3. Create the trigger table: `CREATE TABLE trigger_condition (id int);`
4. Import `flow.yaml` and insert one row into `trigger_condition`.

## Screenshots

<img width="1342" height="376" alt="image" src="https://github.com/user-attachments/assets/5d1789af-e0d3-4236-8fbe-7957e53c380c" />

<img width="1865" height="201" alt="image" src="https://github.com/user-attachments/assets/a4571c70-66f6-495c-8f29-6d49e1ffaaaf" />

<img width="1773" height="838" alt="image" src="https://github.com/user-attachments/assets/2bf4502f-514f-4e5f-8138-86b7f307e2c6" />

## Results
Joined order data delivered to MongoDB by a single flow.

## Next steps
- `docker-compose.yml` for the whole stack
- Error handling and retries
- Data quality checks before the MongoDB load
- Incremental load instead of full refresh
