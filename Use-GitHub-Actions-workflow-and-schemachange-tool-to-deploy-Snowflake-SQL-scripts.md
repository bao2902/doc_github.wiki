# Architecture

<img alt="image" src="https://github.com/user-attachments/assets/55b0e5a1-e253-4559-81d9-2a7e6dd2b81e" />

# Concepts

## schemachange

**schemachange** is an open-source, lightweight database change management tool designed specifically for **Snowflake**. Inspired by traditional migration tools like Flyway and Liquibase, it allows teams to manage their Snowflake database objects (tables, views, stored procedures, roles, permissions) using **Database-as-Code** principles.

Instead of running SQL scripts manually in Snowflake, you store your SQL scripts in a version control system (like Git) and let `schemachange` apply them automatically across your environments (Dev, Test, Prod) through CI/CD pipelines.

---

### How It Works

`schemachange` tracks state by maintaining a metadata table inside your Snowflake database called `SCHEMACHANGE_HISTORY`.

1. **Script Discovery:** `schemachange` scans a specified folder for SQL migration scripts.
2. **History Check:** It queries `SCHEMACHANGE_HISTORY` to see which scripts have already been executed based on their filenames and calculated MD5 checksums.
3. **Execution:** It runs any new or modified scripts sequentially against Snowflake.
4. **Recording:** Once a script finishes executing successfully, `schemachange` records the script name, execution date, and checksum in `SCHEMACHANGE_HISTORY`.

---

### The 3 Types of Migration Scripts

`schemachange` relies on strict naming conventions to determine how and when to execute your SQL files:

**1. Versioned Scripts (Stateful Changes)**

* **Naming:** Starts with `V` followed by a version number, two underscores, and a description.
* **Example:** `V1.1.0__create_customer_table.sql`
* **Behavior:** Executed **exactly once** in strict numerical sequence (`V1.1.0` before `V1.2.0`). Use these for table DDL, schema additions, or data migrations where repeating the execution would cause errors or data corruption.

**2. Repeatable Scripts (Stateless / Idempotent Objects)**

* **Naming:** Starts with `R` followed by two underscores and a description.
* **Example:** `R__create_sales_summary_view.sql` or `R__sp_calculate_tax.sql`
* **Behavior:** Re-executed **every time their file content or checksum changes**. Use these for reusable code objects like views, functions, stored procedures, and dynamic tables that use `CREATE OR REPLACE` syntax.

**3. Always-Run Scripts**

* **Naming:** Starts with `A` followed by two underscores and a description.
* **Example:** `A__grant_read_permissions.sql`
* **Behavior:** Executed **on every single deployment run**, regardless of whether the file has changed. Use these for environment post-checks or global permission enforcement.

---

### Key Features

* **Jinja2 Templating & Environment Variables:** Allows you to parameterize your SQL scripts. For instance, you can reference `{{ vars.SRC_DATABASE }}` inside your SQL and pass different database names per environment (e.g., `DEV_DB`, `PROD_DB`) without altering the SQL script.
* **Declarative Configuration:** Uses a central YAML config file (`schemachange-config.yml`) to define global execution rules, connections, query tags, and variables.
* **CI/CD Native:** Written in Python, making it easy to install (`pip install schemachange`) and integrate into automated pipeline runners like GitHub Actions, GitLab CI, Azure DevOps, or Jenkins.
* **Snowflake Query Tagging:** Automatically attaches custom `QUERY_TAG` session parameters so database administrators can track all deployment activity inside Snowflake's query history logs.

# Use GitHub Actions workflow and schemachange tool to deploy Snowflake SQL scripts

## File Structure

```text
GitHub/
├── .config/
│   └── schemachange-config.yml            # Defines schemachange tool settings, history table tracking, and variables.
├── .github/
│   └── workflows/
│       └── snowflake-deploy.yml           # GitHub Actions workflow that automates Snowflake deployment.
└── migrations/
    └── snowflake/
        ├── A__TF_SP_PROCESS_MONTHLY_INVOICES.SQL  # Always-run script; executes on every single deployment run.
        ├── R__SP_PROCESS_MONTHLY_INVOICES.sql     # Repeatable script; re-runs whenever its contents/checksum change.
        ├── V1.0.0__INVOICE_TABLES.sql             # Versioned script (v1.0.0); creates initial invoice tables once.
        ├── V1.1.0__GLUE_DAL_TABLES.sql            # Versioned script (v1.1.0); creates AWS Glue DAL tables once.
        └── V1.2.0__GLUE_ETL_METRICS.sql           # Versioned script (v1.2.0); creates Glue ETL metrics tables once.
```

## Define schemachange tool configuration

.config\schemachange-config.yml

```yml
config-version: 1
create-change-history-table: true
connection-name: default
query-tag: 'SCHEMACHANGE'
vars:
  SRC_DATABASE: "{{env_var('SNOWFLAKE_DATABASE')}}"
```

The `.config/schemachange-config.yml` file serves as the central configuration file for **schemachange** (a Python-based Lightweight Database Change Management tool for Snowflake). It tells `schemachange` how to connect to Snowflake, how to track executed scripts, and how to resolve variables inside your migration scripts.

Here is a breakdown of what each setting in your file does:

**Configuration Parameters**

* **`config-version: 1`**
Specifies the schema version of the configuration file itself. Version `1` is the current standard configuration schema version for `schemachange`.
* **`create-change-history-table: true`**
Instructs `schemachange` to automatically create the migration history table (`SCHEMACHANGE_HISTORY`) in Snowflake if it does not already exist. This table tracks every deployed script, its checksum, and execution timestamp to prevent applying the same change twice.
* **`connection-name: default`**
Identifies the default connection profile name used when `schemachange` connects to Snowflake. When combined with environment variables in CI/CD pipelines (like GitHub Actions), it uses standard environment variables (`SNOWFLAKE_USER`, `SNOWFLAKE_PASSWORD`, `SNOWFLAKE_ACCOUNT`, etc.) under this default session.
* **`query-tag: 'SCHEMACHANGE'`**
Applies a Snowflake `QUERY_TAG` session parameter to every SQL query executed by `schemachange`. This allows database administrators to easily filter and audit schemachange operations inside Snowflake's `ACCOUNT_USAGE.QUERY_HISTORY` view.
* **`vars:` / `SRC_DATABASE: "{{env_var('SNOWFLAKE_DATABASE')}}"**`
Defines Jinja2 variables that can be used inside your SQL migration scripts (e.g., `USE DATABASE {{ vars.SRC_DATABASE }};`).
* `env_var('SNOWFLAKE_DATABASE')` dynamically extracts the environment variable `SNOWFLAKE_DATABASE` set during execution (such as in your GitHub Actions workflow) and maps it to `SRC_DATABASE`.

## Create GitHub Actions workflow

.github\workflows\snowflake-deploy.yml

```yml
# This is a basic workflow to help you get started with Actions

name: Snowflake Schema Migration

# Controls when the workflow will run
on:
  # Triggers the workflow on push or pull request events but only for the "main" branch
  push:
    branches: [ "develop" ]
  pull_request:
    branches: [ "main" ]

  # Allows you to run this workflow manually from the Actions tab
  workflow_dispatch:

# A workflow run is made up of one or more jobs that can run sequentially or in parallel
jobs:
  # This workflow contains a single job called "build"
  build:
    # The type of runner that the job will run on
    runs-on: ubuntu-latest

    # Steps represent a sequence of tasks that will be executed as part of the job
    steps:
      # Checks-out your repository under $GITHUB_WORKSPACE, so your job can access it
      - name: Checkout repo
        uses: actions/checkout@v4

      - name: Setup Python 3.14
        uses: actions/setup-python@v6
        with:
          python-version: '3.14.5'

      - name: Install schemachange
        run: pip install schemachange==4.3.3

      - name: Run schemachange
        # Exploit the fact that schemachange can use environment variables for configuration.
        env:
          SNOWFLAKE_AUTHENTICATOR: snowflake
          SNOWFLAKE_DATABASE: ${{ vars.SF_SRC_DB }}
          SNOWFLAKE_WAREHOUSE: COMPUTE_WH
          SNOWFLAKE_ACCOUNT: GWEKWZX-CZ48845
          SNOWFLAKE_USER: BAO2902
          SNOWFLAKE_PASSWORD: •••••••••••••••
          SNOWFLAKE_ROLE: ACCOUNTADMIN # Recommended
        
        run: |
          schemachange deploy --config-folder .config \
                              -f $GITHUB_WORKSPACE/migrations/snowflake \
                              -c ${SNOWFLAKE_DATABASE}.SRC_NHE_INSIGHTS.SCHEMACHANGE_HISTORY

```

This GitHub Actions workflow automates database schema migrations to Snowflake using the `schemachange` CLI tool whenever code is pushed or a pull request is created.

Here is a section-by-section breakdown of what this configuration file does:

### 1. Triggers (`on`)

Defines when the pipeline automatically executes:

* **`push` to `develop`:** Runs the migration pipeline immediately when code is committed directly to or merged into the `develop` branch.
* **`pull_request` to `main`:** Runs checks when a Pull Request is opened or updated targeting the `main` branch.
* **`workflow_dispatch`:** Adds a manual "Run workflow" button in the GitHub Actions UI tab.

---

### 2. Environment & Dependencies (`jobs.build.steps`)

Sets up the temporary virtual environment (`ubuntu-latest`) to run the deployment scripts:

1. **`actions/checkout@v4`:** Clones your GitHub repository into the virtual machine so the runner can read your SQL migration files.
2. **`actions/setup-python`:** Installs a Python runtime on the runner (required by `schemachange`, which is a Python-based CLI tool).
3. **`pip install schemachange`:** Installs the `schemachange` package version `4.3.3`.

---

### 3. Execution & Snowflake Connection (`Run schemachange`)

Passes configuration and credentials to `schemachange` via environment variables and runs the deployment command.

**Environment Variables (`env`)**

* **`SNOWFLAKE_AUTHENTICATOR`:** Uses standard username/password authentication (`snowflake`).
* **`SNOWFLAKE_DATABASE`:** Dynamically pulls the target database name from a GitHub repository variable (`vars.SF_SRC_DB`).
* **`SNOWFLAKE_WAREHOUSE` & `SNOWFLAKE_ROLE`:** Specifies `COMPUTE_WH` as the compute warehouse and executes under the `ACCOUNTADMIN` role.
* **`SNOWFLAKE_ACCOUNT` & `SNOWFLAKE_USER`:** Identifies your target Snowflake account locator (`GWEKWZX-CZ48845`) and service user (`BAO2902`).

**Command Execution (`run`)**

```bash
schemachange deploy --config-folder .config \
                    -f $GITHUB_WORKSPACE/migrations/snowflake \
                    -c ${SNOWFLAKE_DATABASE}.SRC_NHE_INSIGHTS.SCHEMACHANGE_HISTORY

```

* **`--config-folder .config`:** Points `schemachange` to read additional settings from your `.config/schemachange-config.yml`.
* **`-f $GITHUB_WORKSPACE/...`:** Tells `schemachange` where to find your SQL migration scripts (`V1.1.1__...sql`).
* **`-c ${SNOWFLAKE_DATABASE}...`:** Specifies the exact table (`SCHEMACHANGE_HISTORY` inside schema `SRC_NHE_INSIGHTS`) used to track which SQL scripts have already been applied to prevent duplicate executions.



