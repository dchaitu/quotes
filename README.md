# quotes

A Python project that loads the same quotes dataset into four different databases and queries it, using one layered structure (models, storages, interactors, views) so the database can be swapped.

## What it does

The data in `updated_quotes.json` (quotes, authors and tags) is written to and read from:

- SQLite with the `sqlite3` module
- SQLite through SQLAlchemy
- MySQL with `mysql-connector`
- PostgreSQL with raw SQL and through SQLAlchemy

Each backend has a `populate_*` script that creates the tables and inserts the data, and a `query_*` script that looks up quotes by id, author, tag or search text.

## Project structure

```
models/        SQLAlchemy models: Author, Quote, Tag, QuoteTag
interactors/   use cases (populate / query) and storage interfaces
storages/      one storage implementation per database
views/         entry-point scripts per database, with docker-compose files for MySQL and Postgres
constants/     shared paths
```

## Tech stack

Python 3, SQLAlchemy, SQLite, MySQL, PostgreSQL, Docker Compose

## How to run

```bash
pip install -r requirements.txt

# SQLite (no setup needed); run from the repo root
python -m views.sqlite.populate_sqlite
python -m views.sqlite.query_sqlite --author "Albert Einstein"
```

For MySQL or PostgreSQL, start the database with the `docker-compose.yml` in the matching `views/` folder, check the connection settings at the top of the view script, then run its `populate_*` and `query_*` scripts the same way.

## Status

Learning project comparing raw SQL and an ORM across several databases.
