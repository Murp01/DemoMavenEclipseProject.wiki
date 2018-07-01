## Summary

There are many different ways to execute the tests from within the project.  For example;

* Cucumber test runner
* Junit test runner

## Junit test runner


1. Create a package within the src/test/java and name it 'runners'
2. Add a class file to the runners package and name it 'TestRunner'
3. Type @RunWith(Cucumber.class) above the public class declaration on the file.  An underline will appear below the RunWith text.  Hover over and import the RunWith class.
4. Type@CucumberOptions() below the RunWith declaration.  Another red line will appear below.  Hover over and import the CucumberOptions class.
Within the parameters of CucumberOptions Type 'features = "", glue={""}, monochrome = true

![](https://github.com/Murp01/Images/blob/master/CucumberMavenWiki/TesTRunners/EmptyTestRunner.PNG)


![](https://github.com/Murp01/Images/blob/master/CucumberMavenWiki/TesTRunners/LocationsAddedToTestRunner.PNG)