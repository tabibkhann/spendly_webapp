# Spendly

A personal expense tracker built with Flask and SQLite. Users can register, log in, record their spending, and see where their money goes.

## Features

- **Accounts:** registration, login and logout, with hashed passwords
- **Expenses:** add, edit and delete expenses in seven categories
- **Dashboard:** total spent, number of transactions, top category, recent transactions and a breakdown by category
- **Date filters:** this month, last month, last 30 days, or a custom range

## Tech stack

Python, Flask, SQLite, Jinja2, HTML, CSS, JavaScript, pytest

## Design choices

- SQL queries use parameters for user input, to prevent SQL injection.
- Expenses are always looked up by both expense and user ID, so users can't view or change each other's records.
- Amounts, categories and dates are validated on the server.
- Database queries are kept separate from the routes, in `database/queries.py`.

## How to run

```bash
git clone https://github.com/tabibkhann/spendly_webapp.git
cd spendly_webapp
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open http://localhost:5001. The database is created on first run, with a demo account:

- **Email:** `demo@spendly.com`
- **Password:** `demo123`

## Tests

```bash
pytest
```

The tests cover the database queries, date filters and adding expenses.

## How it was built

Built feature by feature with Claude Code, starting from a written spec for each one. The specs are in `.claude/specs/`.

## Limitations

- It's set up for local use: before deployment, the secret key should move to an environment variable and debug mode should be turned off.
- Forms don't have CSRF protection yet.
- Editing and deleting expenses don't have automated tests yet.
