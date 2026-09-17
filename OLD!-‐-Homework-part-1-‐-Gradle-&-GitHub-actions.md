# Overview

The goal of this homework is to consolidate your knowledge and practical skills with ground technologies of many real-life projects: Gradle and GitHub. In this assignment, the Java source files of a project are given without any project configuration. Your task is to configure the project so that you can build and run your application using Gradle. Then, you have to add continuous integration workflows testing and assuring the consistent development of your project.

Consult the background materials listed at the bottom of the page if you get stuck.

# Development environment

The initial project is available at https://github.com/ftsrg-edu/ase-labs/tree/hw1-starter . To start the homework, download the branch as a zip or clone *your* repository (where you will upload the solution) and execute the following commands inside it:

```
git remote add ase-labs https://github.com/ftsrg-edu/ase-labs.git
git fetch ase-labs
git switch hw1-starter
git checkout -b hw1
git push -u origin
```

After finishing your assignment, make sure that your solution is available on the `hw1` branch in the GitHub repository that we created for your team under the `ftsrg-ase` GitHub organization (no need to open a pull request).

We use Gradle version 9.0.0 and JDK 21. Make sure you have JDK 21 installed on your computer and you use it in this project (e.g., JAVA_HOME is correctly set, IntelliJ is configured to use this version).

During this task, you need to do two things:

* Configure the Gradle project so that the application can be built.
* Add GitHub continuous integration features to your project.

The initial project only contains the Java source files (and some other auxiliary files). You do not have to (and should not) edit any of these existing files. The README at the project root gives a brief description of the project structure with the role of each subproject. Read this to understand the goal and structure of the project.

# Tasks

## Task 1: Configure the Gradle project

The final goal of this task is that Gradle build should succeed. You are free to do the subtasks below in any order, however, we suggest proceeding as follows:

* Collect the used external dependencies in a [version catalog](https://github.com/ftsrg-edu/ase-labs/wiki/Practice-1-%E2%80%90-Gradle#%EF%B8%8F-specify-the-used-dependencies). You will need the following libraries (and versions):
```
org.junit.jupiter:junit-jupiter-api:5.12.2
org.junit.jupiter:junit-jupiter-engine:5.12.2
org.junit.platform:junit-platform-launcher:1.13.4
org.mockito:mockito-core:5.11.0
org.slf4j:slf4j-api:2.0.12
org.slf4j:slf4j-simple:2.0.12
com.beust:jcommander:1.82
```

* Identify the dependencies of each subproject by looking at the source files: which external dependencies (from the above list) and which other subprojects are used. We suggest to list the needed dependencies by subproject in a notepad (or on paper).

* Add the [root Gradle settings file](https://github.com/ftsrg-edu/ase-labs/wiki/Practice-1-%E2%80%90-Gradle#%EF%B8%8F-specify-the-build-logic-of-subprojects).

* Add the Gradle build files to each subproject declaring the necessary elements (such as plugins, used dependencies and the other necessary configurations).
  - For external dependencies, use the entries that you defined in the version catalog.
  - Pay attention to use the correct method when configuring your dependencies (`implementation`, `api`, `runtimeOnly`, `testImplementation`, etc.)
  - The `app` subproject should be configured as an application with `hu.bme.mit.ase.passwordchecker.app.Main` as the main class.

After finishing the above steps, you should be able to build the project with `./gradlew build` (or `gradlew.bat build`) from the root directory. You can install the application by `./gradlew :app:installDist` and run the app with `./app/build/install/app/bin/app --password <password> --loglevel <log level>`.

## Task 2: Set up continuous integration

The final goal of this task is to have GitHub actions configured to execute continuous integration workflows, and all actions succeed. You will need to set up unit test executions in a matrix build as well as integration tests on each *push*.

Define the following two jobs in the same YAML file:

* Set up [matrix build](https://github.com/ftsrg-edu/ase-labs/wiki/Practice-2-%E2%80%90-GitHub-Actions#task-2-cross-platform-build--matrix-strategy) for building the project and executing the unit tests. Execute the job on the latest Ubuntu and Windows operating systems. In the job, checkout the code, setup Java 21, setup Gradle, and execute Gradle build. Name the job `build`.

* Set up integration tests that should only be executed if the build job succeeds. No need to have a matrix build: it is enough to run this job on `ubuntu-latest`. After setting up the necessary environment (same as the other job), build and install the application (see the command earlier) and run integration tests. Name this job `integration-test`.

  - An integration test aims to check if the whole application works with each update. So the integration test should be a shell script that runs the application and checks if we get the expected outputs.
  - For simplicity, we give a command below that executes the application and tests if the output contains the expected result. Note: `grep` exits with 0 (successful) if the specified text can be found in its input (which is the piped output of our application in this case), and exists with non-zero (error) if the specified text cannot be found.
  - Use this command (you may need to update the path as it may be different in the GitHub actions environment) and run multiple tests similarly testing WEAK, MEDIUM and STRONG inputs as well.
```
./app/build/install/app/bin/app --password 12345678 --loglevel WARN | grep "Strength: WEAK"
```

* Make sure that *all* GitHub actions succeed. You may need a little creativity to achieve this.

* Add a [GitHub actions status badge](https://docs.github.com/en/actions/how-tos/monitor-workflows/add-a-status-badge) to your README file at the project root that reflects the status of your continuous integration job. Pay attention to reference the correct workflow in the correct branch (`hw1`).

<img width="445" height="150" alt="image" src="https://github.com/user-attachments/assets/7f2b5bc0-08cc-458f-983c-d73076680aeb" />

# Background materials

* Build systems and CI/CD lecture (see Moodle)
* Laboratory material:
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-1-%E2%80%90-Gradle
  - https://github.com/ftsrg-edu/ase-labs/wiki/Practice-2-%E2%80%90-GitHub-Actions
* Gradle docs: https://docs.gradle.org/current/userguide/userguide.html
* GitHub docs: https://docs.github.com/en/actions