# GitHub Reusable Workflows

A collection of reusable GitHub Actions workflows.

## Available Workflows

### Maven Build Workflow

Located at: `.github/workflows/ci-maven.yml`

This workflow builds Java projects using Maven with configurable options.

#### Features
- Configurable Java version and distribution
- Maven version selection
- Dependency caching
- Optional test execution
- Artifact upload
- Test results upload

#### Usage

Create a workflow file in your repository (e.g., `.github/workflows/build.yml`):

```yaml
name: Build

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    uses: vigneshsweekaran/github-reusable-workflows/.github/workflows/ci-maven.yml@main
    with:
      # Optional parameters (showing defaults)
      java-version: '17'
      java-distribution: 'temurin'
      maven-version: '3.9.5'
      maven-args: 'clean package'
      cache-dependency-path: '**/pom.xml'
      run-tests: true
```

#### Parameters

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| java-version | No | '17' | Java version to use |
| java-distribution | No | 'temurin' | Java distribution (temurin, adopt, etc) |
| maven-version | No | '3.9.5' | Maven version to use |
| maven-args | No | 'clean package' | Maven build arguments |
| cache-dependency-path | No | '**/pom.xml' | Path to pom.xml for dependency caching |
| run-tests | No | true | Whether to run tests |

#### Examples

1. Basic usage with defaults:
```yaml
jobs:
  build:
    uses: vigneshsweekaran/github-reusable-workflows/.github/workflows/ci-maven.yml@main
```

2. Custom Java and Maven versions:
```yaml
jobs:
  build:
    uses: vigneshsweekaran/github-reusable-workflows/.github/workflows/ci-maven.yml@main
    with:
      java-version: '21'
      maven-version: '3.9.5'
      maven-args: 'clean package -DskipTests'
      run-tests: false
```