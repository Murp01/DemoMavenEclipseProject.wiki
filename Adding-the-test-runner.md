## Summary

There are many different ways to execute the tests from within the project.  For example;

* Cucumber test runner
* Junit test runner

## Junit test runner


1. Create a package within the src/test/java and name it 'runners'
2. Add a class file to the runners package and name it 'TestRunner'
3. Type @RunWith(Cucumber.class) above the public class declaration on the file.  An underline will appear below the RunWith text.  Hover over and import the RunWith class.
4. Type@CucumberOptions() below the RunWith declaration.  Another red line will appear below.  Hover over and import the CucumberOptions class.
5. Within the parameters of CucumberOptions Type 'features = "", glue={""}, monochrome = true

![](https://github.com/Murp01/Images/blob/master/CucumberMavenWiki/TesTRunners/EmptyTestRunner.PNG)

6. Add the location from the src to the features file within the features quotations features = "src/test/resources/functionalTests"
7. The glue parameters will contain the location of all the step definitions classes.  Note: Step definition classes will carried out in the 'Step definitions'

![](https://github.com/Murp01/Images/blob/master/CucumberMavenWiki/TesTRunners/LocationsAddedToTestRunner.PNG)