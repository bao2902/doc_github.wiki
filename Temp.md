

## .config\schemachange-config.yml

```yml
config-version: 1
create-change-history-table: true
connection-name: default
query-tag: 'SCHEMACHANGE'
vars:
  SRC_DATABASE: "{{env_var('SNOWFLAKE_DATABASE')}}"
```

## .github\workflows\snowflake-deploy.yml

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




