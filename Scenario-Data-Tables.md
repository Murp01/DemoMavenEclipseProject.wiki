### Scenario Data Tables

### Scenario data table iteration with placeholders

Create the following Scenario Outline

```
Scenario Outline: Open all stacked tabs
	Given the user is on the Careers homepage
	And clicking on <SecNavTitle> from <PrimNavTitle>
	Examples:
	|SecNavTitle|PrimNavTitle|
	|Meet Us|Title01|
```

This will run one iteration.  Run the Junit test runner to generate the missing step definition code