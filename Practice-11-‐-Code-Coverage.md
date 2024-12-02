Code Coverage

# Initialization

* Download the project ```https://github.com/ftsrg-edu/ase-labs.git```.

* Switch to branch ```practice-2b-end```.

* initiate Gradle build. Wait for indexing to finish.

# Running tests

* Select a simple test ```logic/src/test/java/hu/bme/mit/ase/shingler/logic/TokenizerTests.java''' and select **Right Click | Run TokenizerTest**.

* Observe the result of the unit tests.

![Result of running a single test class.](https://github.com/ftsrg-edu/ase-labs/blob/master/materials/Lab11-Test.png)

* Now select **More Run/Debug | Run TokenizerTest with Coverage. You will notice, that a new window will be available called "Coverage". Here, we can observe different coverage metrics.

![Result of running a single test class.](https://github.com/ftsrg-edu/ase-labs/blob/master/materials/Lab11-Coverage.png)

* Check the code annotated with different coverages.

* Add a new test to improve the *Branch Coverage* of the ```Tokenizer``` class .

* You can run all the tests by **Right click on the subproject (e.g., ```diversity``` or ```similarity```)  | More Run/Debug | Run 'All Tests' with Coverage**. If a new coverage measurement would replace the results of the previous one, a new dialog window will appear asking for approval: Select **Replace Active Suites**.
