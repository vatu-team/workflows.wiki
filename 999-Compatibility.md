# PHP Compatibility

## Installing the test

Add the following workflow to your git repository at `./.github/workflows/php-compatibility.yml` and commit the files to the `main` branch.

```
# Vatu: PHP Compatibility
# Version: 1.0.0
# Author: Michael Bragg <mike@vatu.co.uk>
# yaml-language-server: $schema=https://json.schemastore.org/github-workflow.json

name: "PHP Compatibility"

on:
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}--${{ github.head_ref }}
  cancel-in-progress: true

jobs:

  php-compatibility:

    name: "PHP Compatibility"
    uses: vatu-team/workflows/.github/workflows/php-compatibility.yml@main
    with:
      runs-on: 'self-hosted'
    secrets: inherit
```

## Running the test

1. Open the repository at `https://github.com/vatu-team/{name}`
1. Navigation to the "Actions" tab
1. Select the "PHP Compatibility" workflow from the sidebar
1. Select the "Run Workflow" dropdown and choose the branch to run this test against
1. Select "Run Workflow"

## Adding a false positive to the ignore list.

If you have determined that the failing code is a false positive. For example a fallback function with the same name as a deprecated function name.

Add an ignore rule to the `./config/phpcompatibility.xml.dist` file. Including the Dependency/Plugin name, a description of why you are adding the rule, the rule to ignore, and the file to exclude.

Example:

```
<!--
  Gravity Forms
-->
<!-- False Positive: Used as fallback provided for backwards compatibility. -->
  <rule ref="PHPCompatibility.Variables.RemovedPredefinedGlobalVariables.http_raw_post_dataDeprecatedRemoved">
    <exclude-pattern>/gravityforms/includes/webapi/webapi\.php</exclude-pattern>
  </rule>
```

- The plugin is `Gravity Forms`.
- The description is `False Positive: Used as fallback provided for backwards compatibility.`
- The rule is `PHPCompatibility.Variables.RemovedPredefinedGlobalVariables.http_raw_post_dataDeprecatedRemoved`
- The excluded file is `/gravityforms/includes/webapi/webapi\.php`

