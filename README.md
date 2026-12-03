# Public Reusable Workflows

This folder contains publicly available and safe-to-use GitHub reusable workflows and actions.

## Example Consumer Workflow

```yaml
name: Continuous Integration

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
  workflow_dispatch:

jobs:
  ci:
    uses: Pinehood/ph-reusable-workflows/.github/workflows/node-ci.yml@main
    secrets: inherit
    with:
      ecr_repository: "ph-repo-name"
```

## Flutter: downloading built binaries

`flutter-ci.yml` attaches every APK / AAB / IPA it builds to the workflow run as a
GitHub Actions artifact (`upload_run_artifacts`, on by default, pull requests
included). Open the run → **Artifacts** and download
`<repo>-<branch>-<run number>-apk` (or `-aab` / `-ipa`). Artifacts are kept for
`run_artifact_retention_days` (default 14). Nexus uploads (`upload_to_nexus`) are
independent and still only run on pushes unless `build_on_pull_request` is set.

```yaml
jobs:
  android:
    uses: Pinehood/ph-reusable-workflows/.github/workflows/flutter-ci.yml@main
    secrets: inherit
    with:
      working_directory: "android"
      build_apk: true
      upload_run_artifacts: true        # default
      run_artifact_retention_days: 30   # default 14
```
