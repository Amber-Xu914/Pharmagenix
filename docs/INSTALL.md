# Pharmagenix: installation guide

This guide takes you from an empty machine to the running app in about 15 minutes, most of which is the one-off
reference data import (about 4 minutes). It has been tested on macOS; Windows notes are given where commands differ.

Repository: <https://github.com/Amber-Xu914/Pharmagenix> (public; the default branch `main` is the submitted version)

## 1. Prerequisites

| Software | Version | Notes |
| --- | --- | --- |
| Git | any recent | <https://git-scm.com/downloads> |
| Python | 3.11 or 3.12 | developed on 3.12 |
| MySQL | 8.x | developed on 8.4; macOS: `brew install mysql && brew services start mysql`; Windows: the MySQL Installer |
| API keys | Anthropic (required for LLM reports); OpenAI (optional, comparison model); OncoKB, DrugBank, AlphaGenome (optional) | Without keys the searches, tables and network still work; only the LLM-written report fails (shown as a failed report) |

## 2. Get the code

```bash
git clone https://github.com/Amber-Xu914/Pharmagenix.git
cd Pharmagenix
```

## 3. Create the database

Create an empty database and an app user that can only access it (replace the password with your own):

```bash
mysql -u root -p -e "
  CREATE DATABASE dgi_explorer CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
  CREATE USER 'dgi'@'localhost' IDENTIFIED BY 'choose-a-password';
  GRANT ALL PRIVILEGES ON dgi_explorer.* TO 'dgi'@'localhost';"
```

On macOS with Homebrew, MySQL's root user has no password by default: drop `-p`. If Anaconda is installed, `mysql`
may be Anaconda's old 5.7 client, which cannot log in to MySQL 8.4; call `/opt/homebrew/bin/mysql` instead.

## 4. Install the backend

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## 5. Configure

```bash
cp .env.example .env               # Windows: copy .env.example .env
```

Open `backend/.env` and set at least:

| Setting | Value |
| --- | --- |
| `DATABASE_URL` | `mysql+pymysql://dgi:<your password>@localhost:3306/dgi_explorer?charset=utf8mb4` |
| `SECRET_KEY` | any long random string |
| `ADMIN_TOKEN` | any string; lets you open the admin console without logging in |
| `ANTHROPIC_API_KEY` | your Anthropic key (for the LLM report) |
| `OPENAI_API_KEY` | optional: the comparison model |

Leave the other settings at their defaults. `.env` is ignored by Git, so keys never reach the repository.

## 6. Load the data and start the app

```bash
flask --app run init-db            # create the tables and the default prompt template
flask --app run import-data        # load the 12 reference sources (about 4 minutes, needs internet)
flask --app run seed-demo          # demo accounts (below)
flask --app run run --host 127.0.0.1 --port 5001
```

Open <http://127.0.0.1:5001>. The admin console is at <http://127.0.0.1:5001/admin>.

| Account | Email | Password |
| --- | --- | --- |
| User | `demo@pharmagenix.test` | `Demo1234!` |
| Admin | `admin@pharmagenix.test` | `Admin1234!` |

To stop the app press `Ctrl+C`. Next time, only the last command is needed (after `cd backend` and activating
`.venv`).

## 7. Try it

- **Gene → drugs:** enter `CYP2C19`, keep the default relation types, search.
- **Drug → genes:** enter `clopidogrel` (brand names such as `Plavix` also work).
- **Patient VCF:** choose *Synthetic example*, pick a lung cancer case (e.g. EGFR L858R + T790M), run.

Results open on the **Clinical** tab; **Extra** has the DGI table and network; **Export** downloads the Word report
and a CSV. The full walkthrough is in [USER_MANUAL.md](USER_MANUAL.md).

## 8. Optional

| Task | Command (in `backend/`, with `.venv` active) |
| --- | --- |
| Run the test suite (no database, network or keys needed) | `python -m pytest -q` (152 tests) |
| MLflow tracking: set `MLFLOW_TRACKING_URI=sqlite:///mlflow.db` in `.env`, then open the UI | `flask --app run mlflow-ui` → <http://127.0.0.1:5050> |
| Re-run the deterministic pipeline evaluation | `flask --app run mlflow-eval` |
| Keep the demo working if an external API is down | `flask --app run warm-cache` |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `Access denied for user 'dgi'` | The password in `DATABASE_URL` does not match step 3 |
| `Address already in use` on port 5000/5001 | Use another port, e.g. `--port 5002` (macOS uses 5000 for AirPlay) |
| `ModuleNotFoundError` | The virtual environment is not active: `source .venv/bin/activate` |
| Search works but the LLM summary shows as failed | `ANTHROPIC_API_KEY` is missing or invalid in `.env` (the admin console's failed-response log shows the error) |
| `import-data` stops on one source | Re-run just that source, e.g. `flask --app run import-data pbs` |
