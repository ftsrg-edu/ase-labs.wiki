# Practice 2 – GitHub Actions

This session guides you from no CI to a clean, two-stage GitHub Actions pipeline for a Gradle project. You will evolve a single build job into a cross-platform matrix build, add an E2E integration job that consumes the Linux build output, and finally matrixify the E2E stage as well.

## 🎯 Learning Outcomes

By the end of this session, you will be able to:

- Create a minimal GitHub Actions workflow for a Gradle project
- Configure matrix builds across operating systems
- Publish and consume artifacts between jobs
- Matrixify a downstream E2E integration stage

## Notation

> [!TIP]
> The guide is annotated using the following notation.

Regular text: Information related to the laboratory.

💡 Extra insights about the current topic.

✏️ You should perform some specific exercise.

📋 CHECK: You should check something and write down your experience.

🔍 You should do some research to continue.

## Task 1: Minimal CI – single build job

### ✏️ Create the workflow file

Create `.github/workflows/ci.yml` with the following content:

```yaml
name: Continuous Integration
on:
  push:
    branches:
      - main
jobs:
  build:
    name: Build
    runs-on: ubuntu-latest
    steps:
      - name: Set up JDK 21
        uses: actions/setup-java@v5
        with:
          java-version: 21
          distribution: adopt
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
      - name: Gradle build
        run: ./gradlew build
```

This runs your Gradle build on Ubuntu using Java 21.

📋 **CHECK**: Commit and push your changes. Open the GitHub Actions tab and confirm the build runs and passes on `ubuntu-latest`.

💡 The workflow triggers on every push to any branch (`'**'` matches all branches). In production you might restrict to `main` or use `pull_request`.

💡 `actions/setup-java@v5` installs the selected JDK for this job only. The `distribution: adopt` option selects Eclipse Temurin builds. Using Actions for tool setup keeps runner images minimal and your pipeline reproducible.

💡 `gradle/actions/setup-gradle@v4` configures Gradle and enables build caching (e.g., dependencies and wrapper) inside the runner’s workspace. This reduces subsequent build times. You don’t need to configure cache keys manually for common cases.

## Task 2: Cross-platform build – matrix strategy

### ✏️ Matrixify the `build` job

Update the `build` job to run on Linux, Windows, and macOS:

```yaml
name: Continuous Integration
on:
  push:
    branches:
      - main
jobs:
  build:
    name: Build
    strategy:
      fail-fast: false
      matrix:
        os:
          - ubuntu-latest
          - windows-latest
          - macos-latest
    runs-on: ${{ matrix.os }}
    steps:
      - name: Set up JDK 21
        uses: actions/setup-java@v5
        with:
          java-version: 21
          distribution: adopt
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
      - name: Gradle build
        run: ./gradlew build
```

📋 **CHECK**: Push and commit your changes. Verify three parallel builds start (Linux, Windows, macOS). Note that `fail-fast: false` keeps the other builds running even if one fails.

💡 The matrix strategy is the idiomatic way to scale coverage without copy-pasting jobs. Here, GitHub Actions expands one job definition into three runs (one per OS), all sharing the same steps.

💡 `runs-on: ${{ matrix.os }}` selects the appropriate hosted runner image per matrix value. Images provide preinstalled tools (Git, Java, shells, etc.), but we still set up Java explicitly to control the version.

## Task 3: E2E integration testing of distributed artifacts

Running the build Gradle task only checks the implemented JUnit tests. However, the distributed application artifacts should also be checked, to make sure the applications work as expected.

To do so, we will upload the artifact of one build (in this case the `ubuntu-latest`), and download it from another job.

### ✏️ Extend the workflow with artifacts and a single E2E job

```yaml
name: Continuous Integration
on:
  push:
    branches:
      - main
jobs:
  build:
    name: Build
    strategy:
      fail-fast: false
      matrix:
        os:
          - ubuntu-latest
          - windows-latest
          - macos-latest
    runs-on: ${{ matrix.os }}
    steps:
      - name: Set up JDK 21
        uses: actions/setup-java@v5
        with:
          java-version: 21
          distribution: adopt
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
      - name: Gradle build
        run: ./gradlew build
      - name: Upload Artifacts
        if: ${{ matrix.os == 'ubuntu-latest' }}
        uses: actions/upload-artifact@v4
        with:
          path: |
            **/build/distributions/*

  e2e-integration:
    name: E2E Integration test
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Set up JDK 21
        uses: actions/setup-java@v5
        with:
          java-version: 21
          distribution: adopt
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Download Distribution
        uses: actions/download-artifact@v4
        with:
          name: artifact
          path: artifact
      - name: Extract Distribution
        uses: ihiroky/extract-action@v1
        with:
          file_path: artifact/similarity/build/distributions/similarity.tar
          extract_dir: dist
      - name: Test Similarity
        run: scripts/e2e-integration-test.sh
```

📋 **CHECK**: Push and commit your changes. Confirm only the Ubuntu build uploads artifacts. Confirm the E2E job waits for `build`, downloads the artifact, extracts it, and passes on Ubuntu.

## Task 4: Matrixify the E2E integration

Now run the E2E tests across all three OSes, still consuming the Ubuntu build artifacts. Use OS-appropriate test scripts.

### ✏️ Update the E2E job to a matrix with OS-conditional steps

```yaml
name: Continuous Integration
on:
  push:
    branches:
      - main
jobs:
  build:
    name: Build
    strategy:
      fail-fast: false
      matrix:
        os:
          - ubuntu-latest
          - windows-latest
          - macos-latest
    runs-on: ${{ matrix.os }}
    steps:
      - name: Set up JDK 21
        uses: actions/setup-java@v5
        with:
          java-version: 21
          distribution: adopt
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
      - name: Gradle build
        run: ./gradlew build
      - name: Upload Artifacts
        if: ${{ matrix.os == 'ubuntu-latest' }}
        uses: actions/upload-artifact@v4
        with:
          path: |
            **/build/distributions/*
            **/build/reports/*

  e2e-integration:
    name: E2E Integration test
    needs: build
    strategy:
      fail-fast: false
      matrix:
        os:
          - ubuntu-latest
          - windows-latest
          - macos-latest
    runs-on: ${{ matrix.os }}
    steps:
      - name: Set up JDK 21
        uses: actions/setup-java@v5
        with:
          java-version: 21
          distribution: adopt
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Download Distribution
        uses: actions/download-artifact@v4
        with:
          name: artifact
          path: artifact
      - name: Extract Distribution
        uses: ihiroky/extract-action@v1
        with:
          file_path: artifact/similarity/build/distributions/similarity.tar
          extract_dir: dist
      - name: Test Similarity
        run: scripts/e2e-integration-test.sh
```

📋 **CHECK**: Push and commit your changes. Confirm all build jobs execute correctly.

## Task 5: Add a workflow status badge.

You have now created a functional Github Actions workflow. It is common practice to place a status badge in the readme of the repository, to indicate the status of the main branch.

### ✏️ Add a workflow status badge to your repository

🔍 See the documentation for help at: (https://docs.github.com/en/actions/how-tos/monitor-workflows/add-a-status-badge)

📋 **CHECK**: Push and commit your changes. Check the status badge in the readme of the repository.


