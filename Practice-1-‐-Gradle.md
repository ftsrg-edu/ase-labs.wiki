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
junit = "5.12.2"
junitplatform = "1.13.4"

[libraries]
picocli = { group = "info.picocli", name = "picocli", version.ref = "picoCli" }
slf4j-api = { group = "org.slf4j", name = "slf4j-api", version.ref = "slf4j" }
slf4j-log4j-impl = { group = "org.apache.logging.log4j", name = "log4j-slf4j2-impl", version.ref = "log4j" }
slf4j-logback-impl = { group = "ch.qos.logback", name = "logback-classic", version.ref = "logback" }
junit-platform-launcher = { group = "org.junit.platform", name = "junit-platform-launcher", version.ref = "junitplatform" }
junit-jupiter-core = { group = "org.junit.jupiter", name = "junit-jupiter-api", version.ref = "junit" }
junit-jupiter-engine = { group = "org.junit.jupiter", name = "junit-jupiter-engine", version.ref = "junit" }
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
        languageVersion = JavaLanguageVersion.of(21)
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

## Task 3: Multip-project build configuration

### Why split the project?

✏️ Think about why this project should be split apart. What problems do you see with the current state?

✏️ Now think about what parts to split the project into. Take a look at the Java code and the existing classes.

### ✏️ Split the code accross the subprojects

First, let's create the new subproject directories:

```bash
mkdir -p lib/src/main/java/hu/bme/mit/ase/shingler/lib
mkdir -p logic/src/{main,test}/java/hu/bme/mit/ase/shingler/logic
mkdir -p similarity/src/{main,test}/java/hu/bme/mit/ase/shingler/similarity
mkdir -p diversity/src/{main,test}/java/hu/bme/mit/ase/shingler/diversity
mkdir -p {similarity,diversity}/src/main/resources
mkdir -p logic/src/test/resources
```

Next, move the source files from the root `src/` to the appropriate subproject directories:

```bash
mv src/main/java/hu/bme/mit/ase/shingler/lib/ lib/src/main/java/hu/bme/mit/ase/shingler/
mv src/main/java/hu/bme/mit/ase/shingler/logic/ logic/src/main/java/hu/bme/mit/ase/shingler/
mv src/test/java/hu/bme/mit/ase/shingler/logic/ logic/src/test/java/hu/bme/mit/ase/shingler/
mv src/main/java/hu/bme/mit/ase/shingler/diversity/ diversity/src/main/java/hu/bme/mit/ase/shingler/
mv src/test/java/hu/bme/mit/ase/shingler/diversity/ diversity/src/test/java/hu/bme/mit/ase/shingler/
mv src/main/java/hu/bme/mit/ase/shingler/similarity/ similarity/src/main/java/hu/bme/mit/ase/shingler/
mv src/test/java/hu/bme/mit/ase/shingler/similarity/ similarity/src/test/java/hu/bme/mit/ase/shingler/
```

Next, distribute the logging configuration files in the subprojects:

```bash
cp src/main/resources/log4j2.properties logic/src/test/resources/log4j2.properties
mv src/main/resources/log4j2.properties diversity/src/main/resources/log4j2.properties
```

Finally, remove the now empty root `src/` directory.

Each subproject has its own main and test code isolated. This allows the subprojects to be compiled separately and incrementally, and also helps maintaining a clean architecture.

### ✏️ Specify the build logic of subprojects

Remove `build.gradle.kts`, as we won't need it anymore.

Update `settings.gradle.kts` to let Gradle know what subprojects to include:

```kotlin
include(
    "lib",
    "logic",
    "similarity",
    "diversity"
)
```

💡 Since these files are Kotlin scripts, you can include arbitrary Kotlin code, such as functions, loops, etc.

Each module needs its own `build.gradle.kts` file, that configures its build. Since the subprojects now depend on each other, we can introduce the `java-library` plugin, that handles transitive dependencies accross subprojects.

#### **lib/build.gradle.kts**

This is a library module used accross the whole project. Since it does not have entry main functions or tests, only the `java` plugin is needed.

```kotlin
plugins {
    `java`
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}
```

#### **logic/build.gradle.kts**

This module contains the implementation classes of the lib subproject. Since these classes use the SLF4J loggin API, which must be used by dependent subprojects as well, we must use the `java-library` plugin and the `api` dependencies.

```kotlin
plugins {
    `java-library`
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    // api: these dependencies will also be included transitively in subprojects that depend on this one
    api(project(":lib"))
    api(libs.slf4j.api)

    // enough to set it for just tests
    testRuntimeOnly(libs.slf4j.log4j.impl)

    testImplementation(libs.junit.jupiter.core)
    testRuntimeOnly(libs.junit.jupiter.engine)
    testRuntimeOnly(libs.junit.platform.launcher)
}

tasks.test {
    useJUnitPlatform()
    testLogging.showStandardStreams = true
}
```

#### **diversity/build.gradle.kts**

This project contains the diversity application specific code and entry points. Thus, we need the `java` and `application` plugins.

```kotlin
plugins {
    `java`
    application
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation(project(":logic")) // will include lib and slf4j implicitly
    implementation(libs.picocli)
    
    runtimeOnly(libs.slf4j.log4j.impl)

    testImplementation(libs.junit.jupiter.core)
    testRuntimeOnly(libs.junit.jupiter.engine)
    testRuntimeOnly(libs.junit.platform.launcher)
}

application {
    mainClass = "hu.bme.mit.ase.shingler.diversity.DiversityApp"
}

tasks.test {
    useJUnitPlatform()
    testLogging.showStandardStreams = true
}
```

#### **similarity/build.gradle.kts**

This project contains the similarity application specific code and entry points, similarly to the diversity subproject.

To demonstrate the benefit of using the same SLF4J API but different runtime logging dependencies, let's use the logback implementation here.

```kotlin
plugins {
    `java`
    application
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation(project(":logic")) // will include lib and slf4j implicitly
    implementation(libs.picocli)
    
    runtimeOnly(libs.slf4j.logback.impl) // using the logback logger implementation

    testImplementation(libs.junit.jupiter.core)
    testRuntimeOnly(libs.junit.jupiter.engine)
    testRuntimeOnly(libs.junit.platform.launcher)
}

application {
    mainClass = "hu.bme.mit.ase.shingler.similarity.SimilarityApp"
}

tasks.test {
    useJUnitPlatform()
    testLogging.showStandardStreams = true
}
```

Logback also needs to be configured, add the following `logback.xml` file to `similarity/src/main/resources/`

```xml
<configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <root level="debug">
        <appender-ref ref="STDOUT" />
    </root>
</configuration>
```

### Try out the build

📋 Run: `./gradlew build`. You should see successful compilation and test of all subprojects.

📋 To run subproject-specifc task, add the full name of the task separated by `:` characters: e.g., `./gradlew :similarity:dependencies` to view the dependency tree of the similarity subproject.

## Task 4: Extract common build logic

Duplicating configurations across subprojects leads to maintenance issues, especially when bumping versions. Use Gradle's `buildSrc` to create reusable convention plugins.

### ✏️ Create the `buildSrc` Directory

```bash
mkdir -p buildSrc/src/main/kotlin
```

💡 This is a special subproject for gradle that is used as a `plugin` source project.

### ✏️ Create `buildSrc/settings.gradle.kts`

```kotlin
dependencyResolutionManagement {
    versionCatalogs {
        create("libs") { // use the same version catalog as the other subprojects
            from(files("../gradle/libs.versions.toml"))
        }
    }
}
```

### ✏️ Create `buildSrc/build.gradle.kts`

```kotlin
plugins {
    `kotlin-dsl` // enables Kotlin-DSL scripts
}

repositories {
    mavenCentral()
}

dependencies {
    // needed to access the version catalog
    // https://github.com/gradle/gradle/issues/15383
    implementation(files(libs.javaClass.superclass.protectionDomain.codeSource.location))
}
```

### ✏️ Create our custom convention plugin

In practice projects would have several convention plugins, but for simplification we will only have one.

Create a file at `buildSrc/src/main/kotlin` called `java.gradle.kts`

```kotlin
// set the full name of the plugin to `hu.bme.mit.ase.shingler.gradle.java`
package hu.bme.mit.ase.shingler.gradle

import org.gradle.accessors.dm.LibrariesForLibs

plugins {
    java
    jacoco
    `java-library`
}

java {
    toolchain {
        // Sets the used JDK version to 21
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

tasks {
    test {
        useJUnitPlatform()
        testLogging.showStandardStreams = true
        finalizedBy(jacocoTestReport)
    }
    jacocoTestReport {
        inputs.files(test.get().outputs)
    }
}

val libs = the<LibrariesForLibs>()

dependencies {
    testImplementation(libs.junit.jupiter.core)

    testRuntimeOnly(libs.junit.jupiter.engine)
    testRuntimeOnly(libs.junit.platform.launcher)
}
```

This plugin configures Java, JUnit and JaCoCo - this is a bit overkill, since `lib` does not use tests, in practice this could be split into several plugins.

### ✏️ Update the subprojects build configuration

Simplify each subproject's `build.gradle.kts`:

**lib/build.gradle.kts**:

```kotlin
plugins {
    id("hu.bme.mit.ase.shingler.gradle.java")
}
```

**logic/build.gradle.kts**:

```kotlin
plugins {
    id("hu.bme.mit.ase.shingler.gradle.java")
}

dependencies {
    api(project(":lib"))
    api(libs.slf4j.api)

    testRuntimeOnly(libs.slf4j.log4j.impl)
}
```

**similarity/build.gradle.kts**:

```kotlin
plugins {
    id("hu.bme.mit.ase.shingler.gradle.java")
    application
}

application {
    mainClass = "hu.bme.mit.ase.shingler.similarity.SimilarityApp"
}

dependencies {
    implementation(project(":logic"))

    implementation(libs.picocli)

    runtimeOnly(libs.slf4j.logback.impl)
}
```

**diversity/build.gradle.kts**:

```kotlin
plugins {
    id("hu.bme.mit.ase.shingler.gradle.java")
    application
}

application {
    mainClass = "hu.bme.mit.ase.shingler.diversity.DiversityApp"
}

dependencies {
    implementation(project(":logic"))

    implementation(libs.picocli)

    runtimeOnly(libs.slf4j.log4j.impl)
}
```

📋 Re-run the build: `./gradlew build`. All modules should continue to compile and test successfully.

## Further reading

- [Gradle User Guide](https://docs.gradle.org/current/userguide/userguide.html)
- [Multi-project Builds](https://docs.gradle.org/current/userguide/multi_project_builds.html)
- [buildSrc Convention Plugins](https://docs.gradle.org/current/userguide/sharing_build_logic_between_subprojects.html)
