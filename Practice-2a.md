## Practice 2a - Simple Gradle CI/CD

### Prerequisites

- Personal GitHub account
- JDK 21, IntelliJ, Git, Gradle

Install Gradle - Linux

```
sudo apt install zip
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install gradle
```

### Tasks

#### Task 0 - Preparations

1. Create a new *public, personal* GitHub repository
   - Essential to be public to use GitHub Actions!
   - Init the repository and clone to your machine.
   - Add ase-labs as remote repository: `git remote add ase-labs https://github.com/ftsrg-edu/ase-labs.git`
   - Pull ase-labs `git fetch ase-labs`
   - Clone practice-2a-start branch `git switch practice-2a`
   - Push to your repository `git push -u origin`
2. Examine src directory

#### Task 1 - Create Gradle project

1. Execute `gradle init` in the root directory of the project
   - Continue overwrite
   - Basic project
   - Name: Shingler
   - All else default
2. Examine generated files
3. Set `gradlew` executable: `git update-index --chmod=+x ./gradlew`
4. Commit and push added files.

#### Task 2 - Configure Gradle build

1. Setup Java compilation
   - Add the Java plugin
     ```kotlin
     plugins { 
         java
     }
     ```
   - Configure JDK version to `Java 21`
     ```kotlin
     java.toolchain {
         languageVersion.set(JavaLanguageVersion.of(21))
     }
     ```
   - Add missing dependencies required for compilation
     ```kotlin
     repositories {
         mavenCentral()
     }
     
     val slf4jVersion = "1.7.36"
     val log4jVersion = "2.23.1"
     val picoCliVersion = "4.7.6"
     
     dependencies {
         implementation("org.slf4j:slf4j-api:$slf4jVersion") // logging API: slf4j
         implementation("info.picocli:picocli:$picoCliVersion")
         
         runtimeOnly("org.apache.logging.log4j:log4j-slf4j-impl:$log4jVersion") // logging implementation: log4j
     }
     ```
   - CHECK: `./gradlew assemble` task should execute without fail.

2. Setup runnable distribution creation
   - Add Application plugin
     ```kotlin
     plugins { 
         application
     }
     ```
   - Configure application plugin
     ```kotlin
     application {
         mainClass = "hu.bme.mit.ase.shingler.similarity.SimilarityApp"
     }
     
     tasks.distZip {
         enabled = false
     }
     ```
   - CHECK: Run `./gradlew assemble` task again, `build/distributions` should contain a tar file with all necessary artifacts packaged.

3. Setup testing, add Jacoco plugin
   - Add missing test dependencies
     ```kotlin     
     val junitVersion = "5.10.0"
     
     dependencies {
         testImplementation("org.junit.jupiter:junit-jupiter-api:$junitVersion")

         testRuntimeOnly("org.junit.jupiter:junit-jupiter-engine:$junitVersion")
     }
     ```
   - Add Jacoco plugin and configure test tasks
     ```kotlin    
     plugins { 
         jacoco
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
     ```
   - CHECK: `./gradlew build` task should execute without fail - assemble and check.
4. Commit and push added files.

#### Task 3 - Setup GitHub Actions CI

1. Create new `.github/workflows` directory
2. Create new `build.yml` file in `.github/workflows` directory
   ```yaml
    name: Continuous Integration
    on:
      push:
        branches:
          - '**'
    jobs:
      build:
        name: Build
        runs-on: ubuntu-latest
        permissions:
          contents: read
        steps:
          - name: Set up JDK 21
            uses: actions/setup-java@v4
            with:
              java-version: 21
              distribution: adopt
          - name: Checkout code
            uses: actions/checkout@v4
          - name: Setup Gradle
            uses: gradle/actions/setup-gradle@v4
          - name: Gradle build
            run: ./gradlew build
          - name: Upload Artifacts
            uses: actions/upload-artifact@v4
            with:
              path: |
                build/distributions/*
                build/reports/*

   ```
3. Commit and push added files.
4. CHECK: GitHub should automatically run the whole build process.

### Supplementary Material

 - https://docs.gradle.org/current/userguide/getting_started_eng.html
 - https://docs.github.com/en/actions
 - https://community.gradle.org/cookbook/ci/github-actions/