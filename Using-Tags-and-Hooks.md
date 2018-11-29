### Adding tags to the test runner

Update the test runner

```@RunWith(Cucumber.class)
@CucumberOptions(
		features = "src/test/resources/CareersTests"
		,glue = {"stepDefinitions","stepDefinitionsCareers"}
		,monochrome = true
		,tags = {"@testruns"}
		)

public class TestRunner {
}
```

### Add tag to the scenarios that are to be ran from test runner

```
Feature: Primary Navigation


@testruns	
Scenario: Click on Linklaters home button
	Given the user is on the Careers homepage
	And clicking on the "Title03" title from the careers primary navigation
	When clicking on the Linklaters home button
	Then the user is on the Careers homepage
	

Scenario: Click on each primary navigation title
	Given the user is on the Careers homepage
	When clicking on the "Title03" title from the careers primary navigation
	Then "Title03" careers page is open

Scenario: Select languages from the primary navigation
	Given the user is on the Careers homepage
	When "Location03" is selected from the location select drop down box
	Then the "Location03" version of the site will be opened
```
This will run only the scenario highlight with @testruns (Click on Linklaters home button)

### Run multiple scenarios

### Test set Up hook

I have added the Test set up and tear down into the common class.  It doesn't matter where it is added but it will run before each scenario executed in the test runner.

```
	@Before
	public void testSetUp() {
	  System.out.println("Test set up");
	}
```

A red squiggly line will appear below @Before.  Hover over to reveal the quick fix menu.  There will be two options to fix the issue by using class imports.  We will want to import the @Before class from Cucumber (not Junit despite tests being ran from there) so select 'import 'After' (cucumber.api.java) from the quick fix menu.  The import will appear at the top of the class (just below the package declaration.

```
import cucumber.api.java.Before;
```

### Test tear down

```
	@After
	public void testTearDown() {
		System.out.println("Test tear down");
	}
```

```
import cucumber.api.java.After;
```

## Adding tags to hooks

You can also put a tag within a hooks parameters.  
```
	@Before("@Chrome")
	public void setup() {
		System.setProperty("webdriver.chrome.driver", "C:\\Users\\pmurp\\eclipse-workspace\\WebdriverUniversityFramework\\src\\test\\java\\resources\\chromedriver.exe");
		this.driver = new ChromeDriver();
		this.driver.manage().window().maximize();
		this.driver.manage().timeouts().pageLoadTimeout(60, TimeUnit.SECONDS);
	}
```

This way you can create a hook that will only be ran with specific tags.  This can come in handy if you have hooks for each browser type.

```
@Testing @Chrome	
Scenario Outline: Login to account with credentials
	Given user navigates to "<url>"
	And user clicks on the login portal button
	And user enters "<username>" username
	And user enters "<password>"
	When user clicks on the login button
	Then the user should be prompted with the following prompt alert "<message>"
```

You can then add the browser tag to run all tests that have been tagged for that browser or add an extra tag to run only specific browser tests.  Add the tags to the main testrunner.

```
		tags = {"@Chrome, @Testing"},
```
