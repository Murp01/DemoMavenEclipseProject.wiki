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