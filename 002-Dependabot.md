# Dependabot

## Auto Merge

This workflow is used to merge pull requests created by Dependabot.
It requires all workflow tests to be successful. Tests can be included and remove by adjusting the `workflows:` array.

### Usage

In a project repository, add in the file `.github/workflows/dependabot-auto-merge.yml`.

```yml
# Vatu:   Dependabot Auto Merge
# Version 1.0.0
# Author: Michael Bragg <mike@vatu.co.uk>
# yaml-language-server: $schema=https://json.schemastore.org/github-workflow.json

name: "Dependabot Auto Merge"

on:
  workflow_run:
    workflows: ["Static Analysis"]
    types:
      - completed

concurrency:
  group: ${{ github.workflow }}--${{ github.ref_name || github.sha }}
  cancel-in-progress: false

jobs:

  auto-merge:

    # Conditions for running workflow (project specific).
    if: >
      github.actor == 'dependabot[bot]' &&
      github.event.workflow_run.conclusion == 'success'
    name: "Auto Merge"
    uses: vatu-team/workflows/.github/workflows/auto-merge-pr.yml@1.0.0
    with:
      runs-on: 'self-hosted'
    secrets:
      BOT_ID: ${{ secrets.VATU_BOT_ID }}
      BOT_KEY: ${{ secrets.VATU_BOT_KEY }}

```