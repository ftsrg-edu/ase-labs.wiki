# Practice 1 - Gradle

This session guides you through building a modular Java application using Gradle. Your goal is to transform a Java project into a clean, multi-module project with shared build logic and modern best practices.

## 🎯 Learning Outcomes

By the end of this session, you will be able to:

- Create Gradle projects from scratch
- Build and configure multi-module Gradle projects
- Set up simple build workflows

## Notation

> [!TIP]
> The guide is annotated using the following notation.

Regular text: Information related to the laboratory.

💡 Extra insights about the current topic.

✏️ You should perform some specific exercise.

📋 **CHECK:** You should check something and write down your experience.

🔍 You should do some research to continue.

## Planned Project Structure

```md
shingler/
├── lib/
├── logic/
├── similarity/
├── diversity/
├── buildSrc/
├── gradle/
│   └── libs.versions.toml
├── settings.gradle.kts
└── build.gradle.kts
```

## Task 1: Project Initialization

### ✏️ Initialize the Gradle project

Run the following command in some folder on your system.

```bash
mkdir shingler && cd shingler
gradle init --type basic --dsl kotlin --project-name shingler --no-incubating
gradle wrapper --gradle-version 9.0.0
chmod +x gradlew
```

📋 **CHECK:** The script should have created a new folder called `shingler`. Gradle also generated wrapper files and a minimal build script.

💡 The --dsl kotlin selects the now standard Kotlin DSL. The --no-incubating flag avoids experimental features for stability.

### ✏️ Download and unzip the starter project

Download the provided starter project zip file from the course materials.

Next, unzip it into the folder you previously created. This should place the Java source files in `src/main/java`, log4j configuration in `src/main/resources`, and test files in `src/test/java/`. These directories are standard conventions for Gradle Java projects.

💡 The starter project "Shingler" is a simple Java application capable of determining the similarity of 2 text files; a naive plagium detector.

The code in its current state is unrunnable, as it requires external libraries. We could configure the `javac` compiler to know where to find these, however, it can get out of hand in the long run. This is the motivation for tools such as Gradle: they simplify the compilation and testing of complex projects.

## Task 2: Single-project build configuration

The simplest way to use Gradle is to configure the whole project as a singular root project.

### ✏️ Specify the used dependencies

Edit the `gradle/libs.versions.toml` file in the root directory, and add the following entries:

```toml
[versions]
picoCli = "4.7.7"
slf4j = "2.0.17"
log4j = "2.25.1"
logback = "1.5.18"
jUnit = "5.12.2"
jUnitPlatform = "1.13.4"

[libraries]
picocli = { group = "info.picocli", name = "picocli", version.ref = "picoCli" }
slf4j-api = { group = "org.slf4j", name = "slf4j-api", version.ref = "slf4j" }
slf4j-log4j-impl = { group = "org.apache.logging.log4j", name = "log4j-slf4j2-impl", version.ref = "log4j" }
slf4j-logback-impl = { group = "ch.qos.logback", name = "logback-classic", version.ref = "logback" }
junit-platform-launcher = { group = "org.junit.platform", name = "junit-platform-launcher", version.ref = "jUnitPlatform" }
junit-jupiter-core = { group = "org.junit.jupiter", name = "junit-jupiter-api", version.ref = "jUnit" }
junit-jupiter-engine = { group = "org.junit.jupiter", name = "junit-jupiter-engine", version.ref = "jUnit" }
```

Version catalogs centralize dependency versions used by Gradle. They serve as a single source of truth for used external dependencies, usable accross sub-projects, and also by external tools (such as GitHub's Dependabot).

### ✏️ Configure the Java compiler

Open the root `build.gradle.kts` file and replace the content with:

```kotlin
plugins {
    java
}

repositories {
    // adds the "https://mvnrepository.com/repos/central" maven repository as dependency source
    mavenCentral()
}

java {
    toolchain {
        // Sets the used JDK version to 21
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

dependencies {
    // Dependencies required for compilation and execution
    implementation(libs.slf4j.api)
    implementation(libs.picocli)

    // Dependencies that are only required during execution
    runtimeOnly(libs.slf4j.log4j.impl)
    
    // Test dependencies (only used during testing)
    testImplementation(libs.junit.jupiter.core)
    testRuntimeOnly(libs.junit.jupiter.engine)
    testRuntimeOnly(libs.junit.platform.launcher)
}
```

Gradle uses plugins for everything. The `java` plugin handles java sources, compilation, dependency management, etc. The default configuration uses the same project layout as we do, so no need to configure. We do need to specify the used JDK version, which we can do by configuring the used java toolchain. Finally, we must set the used dependencies using the previously configured version catalog.

> [!WARNING]
> You might need to reload the Gradle configuration for the IDE content assist to work correctly!

📋 **CHECK:** Try and compile the project: `./gradlew assemble`. It should compile successfully without errors.

### ✏️ Configure testing

Next, configure JUnit and JaCoCo.

```kotlin
plugins {
    jacoco
}

tasks {
    test {
        useJUnitPlatform()
        testLogging.showStandardStreams = true
        // Specify that after this task jacoco must also run (at some point)
        finalizedBy(jacocoTestReport)
    }
    
    jacocoTestReport {
        // Specify that this task uses the test task's outputs
        inputs.files(test.get().outputs)
    }
}
```

Modern JUnit (v5+) uses the JUnit Platform executor. It must be configured for backwards compatibility. JaCoCo by default does not configure a test task as input, as in practice tests can be quite complex. In our case the test reports simply use the test outputs as input, and are always run after tests.

📋 **CHECK:** Try and build the project: `./gradlew build`. The build task depends on the `assemble` and `test` tasks, thus the project should compile, than the tests should be run. Notice however, that the `assemble` task is skipped. Why could this be? Try to run the `build` task again. What happens now? Why?

### ✏️ Distribute as an application

Finally, configure the `application` plugin to build an executable distribution

```kotlin
plugins {
    application
}

application {
    mainClass = "hu.bme.mit.ase.shingler.similarity.SimilarityApp"
}
```

The application plugin creates platform independent executables (a shell script and a bat script) that configure the java classpath, and executes the specified class's `main` function. It provides various tasks:

- `run` to run the application
- `distZip` and `distTar` to create the distribution itself
- `installDist` that installs the distribution into the `build/install` directory

📋 **CHECK:** Install the application: `./gradlew installDist`. Next, run the application using the following command:

```bash
./build/install/shingler/bin/shingler muse1.txt muse2.txt
```

It should output the similarity computation logs, and a final verdict of `Similarity:0.9000325774286236`.

💡 IntelliJ can also integrate into Gradle's build system, and execute the appropriate tasks when running and debugging the application.

## Task 3: Splitting into modules (30 min)

### Why split the project?

Monolithic projects become hard to maintain as they grow: dependencies are tangled, builds are slow, and reusability is limited. Splitting into modules promotes separation of concerns, faster incremental builds, and better dependency management. Each module can have isolated tests and be reused independently.

### What parts to split into?

Based on the package structure:

- `lib`: Core utilities and shared helpers (e.g., string manipulation, basic data structures). No dependencies.
- `logic`: Business logic components (e.g., core algorithms). Depends on `lib`.
- `similarity`: Similarity calculation features and the main `SimilarityApp`. Depends on `lib` and `logic`.
- `diversity`: Diversity metrics and a separate `DiversityApp`. Depends on `lib` and `logic`.

This creates a layered architecture: utilities → logic → applications.

### ✏️ Step 3.1: Create Subproject Directories and Move Sources

```bash
mkdir -p lib/src/{main,test}/java
mkdir -p logic/src/{main,test}/java
mkdir -p similarity/src/{main,test}/java
mkdir -p diversity/src/{main,test}/java
```

Move the source files from the root `src/` to the appropriate subproject directories:

- Move `hu/bme/mit/ase/shingler/lib/` to `lib/src/main/java/`
- Move `hu/bme/mit/ase/shingler/logic/` to `logic/src/main/java/`
- Move `hu/bme/mit/ase/shingler/similarity/` to `similarity/src/main/java/`
- Move `hu/bme/mit/ase/shingler/diversity/` to `diversity/src/main/java/`
- Do the same for test sources (e.g., `*_Test.java` files).

Remove the now-empty root `src/` directory.

💡 Each subproject gets its own `src/main/java` and `src/test/java` for isolation. Use your IDE's refactoring tools to move packages safely, updating imports as needed.

### ✏️ Step 3.2: Define Modules in settings.gradle.kts

Update `settings.gradle.kts`:

```kotlin
rootProject.name = "shingler"

include(
    "lib",
    "logic",
    "similarity",
    "diversity"
)
```

💡 Including modules here registers them with the Gradle build system. Gradle will now treat these as subprojects.

### ✏️ Step 3.3: Add Build Configuration for Each Subproject

Each module needs its own `build.gradle.kts` file. These will initially duplicate some root configuration; we'll refactor redundancy in Task 4.

**lib/build.gradle.kts** (library module, no application plugin):

```kotlin
plugins {
    `java-library`
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

repositories {
    mavenCentral()
}

dependencies {
    // No external deps; tests use JUnit
    testImplementation(libs.junit.jupiter.api)
    testRuntimeOnly(libs.junit.jupiter.engine)
}

tasks.test {
    useJUnitPlatform()
    testLogging.showStandardStreams = true
}
```

**logic/build.gradle.kts** (depends on lib via API for public interfaces):

```kotlin
plugins {
    `java-library`
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

repositories {
    mavenCentral()
}

dependencies {
    api(project(":lib"))  // API exposure: consumers see lib's public API
    testImplementation(libs.junit.jupiter.api)
    testRuntimeOnly(libs.junit.jupiter.engine)
}

tasks.test {
    useJUnitPlatform()
    testLogging.showStandardStreams = true
}
```

**similarity/build.gradle.kts** (application module, depends on implementation):

```kotlin
plugins {
    `java-library`
    application
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation(project(":lib"))   // Internal use only
    implementation(project(":logic")) // Internal use only
    implementation(libs.slf4j.api)
    implementation(libs.picocli)
    testImplementation(libs.junit.jupiter.api)
    testRuntimeOnly(libs.junit.jupiter.engine)
}

application {
    mainClass.set("hu.bme.mit.ase.shingler.similarity.SimilarityApp")
}

tasks.test {
    useJUnitPlatform()
    testLogging.showStandardStreams = true
}
```

**diversity/build.gradle.kts** (similar to similarity):

```kotlin
plugins {
    `java-library`
    application
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation(project(":lib"))
    implementation(project(":logic"))
    implementation(libs.slf4j.api)
    implementation(libs.picocli)
    testImplementation(libs.junit.jupiter.api)
    testRuntimeOnly(libs.junit.jupiter.engine)
}

application {
    mainClass.set("hu.bme.mit.ase.shingler.diversity.DiversityApp")
}

tasks.test {
    useJUnitPlatform()
    testLogging.showStandardStreams = true
}
```

💡 Use `api` for dependencies that should be exposed to consumers (e.g., lib's interfaces). Use `implementation` for internal deps to reduce transitive dependencies. The root `build.gradle.kts` can now be minimal or removed if not needed.

📋 After setting up, run: `./gradlew build`. You should see successful compilation of all subprojects.

🔍 Inspect artifacts under each subproject's `build/` folder or use: `./gradlew :similarity:dependencies` to view dependency tree.

💡 If builds fail, check imports in moved files (e.g., update to use `project(":lib")` paths) and ensure test classes reference correct packages.

## Task 4: Reduce Redundancy via buildSrc (25 min)

Duplicating configurations across modules leads to maintenance issues. Use Gradle's `buildSrc` to create reusable convention plugins.

### ✏️ Step 4.1: Create buildSrc Directory

```bash
mkdir -p buildSrc/src/main/kotlin
```

💡 This is a special directory in Gradle recognized for custom build logic. Changes here trigger automatic recompilation.

### ✏️ Step 4.2: Create buildSrc/build.gradle.kts

```kotlin
plugins {
    `kotlin-dsl`  // Enables building Kotlin DSL scripts
}

repositories {
    mavenCentral()
}
```

💡 This allows building Kotlin-based convention plugin scripts. No further config needed for basic use.

### ✏️ Step 4.3: Add Reusable Convention Plugin

Save the following as `buildSrc/src/main/kotlin/java-convention.gradle.kts`:

```kotlin
// Shared configuration for all Java modules
plugins {
    `java-library`  // Base plugin for libraries
    jacoco          // Code coverage
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

repositories {
    mavenCentral()
}

dependencies {  // Shared test dependencies
    testImplementation(libs.junit.jupiter.api)
    testRuntimeOnly(libs.junit.jupiter.engine)
}

tasks.withType<Test> {
    useJUnitPlatform()
    testLogging.showStandardStreams = true
    finalizedBy(jacocoTestReport)
}

jacocoTestReport {
    reports {
        xml.required.set(true)
        html.required.set(true)
    }
}
```

💡 This plugin applies common settings. For application modules, we'll extend it.

Create `buildSrc/src/main/kotlin/application-convention.gradle.kts` for app-specific logic:

```kotlin
plugins {
    id("java-convention")
    application
}

application {
    // Main class set per-module
}
```

### ✏️ Step 4.4: Update Subproject build.gradle.kts Files

Simplify each subproject's `build.gradle.kts`:

**lib/build.gradle.kts**:

```kotlin
plugins {
    id("java-convention")
}
```

**logic/build.gradle.kts**:

```kotlin
plugins {
    id("java-convention")
}

dependencies {
    api(project(":lib"))
}
```

**similarity/build.gradle.kts**:

```kotlin
plugins {
    id("application-convention")
}

application {
    mainClass.set("hu.bme.mit.ase.shingler.similarity.SimilarityApp")
}

dependencies {
    implementation(libs.slf4j.api)
    implementation(libs.picocli)
    implementation(project(":lib"))
    implementation(project(":logic"))
}
```

**diversity/build.gradle.kts** (similar):

```kotlin
plugins {
    id("application-convention")
}

application {
    mainClass.set("hu.bme.mit.ase.shingler.diversity.DiversityApp")
}

dependencies {
    implementation(libs.slf4j.api)
    implementation(libs.picocli)
    implementation(project(":lib"))
    implementation(project(":logic"))
}
```

📋 Re-run the build: `./gradlew clean build`. All modules should continue to compile and test successfully.

💡 Convention plugins in buildSrc promote consistency and eliminate repetition. The version catalog is automatically available in buildSrc and subprojects.

🔍 For more on convention plugins: Search for "Gradle convention plugins" in the official docs.

## Supplementary Material

- https://docs.gradle.org/current/userguide/getting_started_eng.html
- https://docs.gradle.org/current/userguide/multi_project_builds.html
- https://docs.gradle.org/current/userguide/platforms.html (for version catalogs)
