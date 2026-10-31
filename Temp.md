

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