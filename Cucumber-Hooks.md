NOTE: LOOK INTO RUNNING HOOKS ON ONLY SCENARIOS WHICH HAVE SPECIFIC TAGS

## What are Cucumber hooks?


## How to implement Cucumber hooks

## Implement @Before @After


This can be used to launch the webdriver and perhaps also launch the webpage.

1. Create a Hooks step definition page and extend to the abstractStepDefPage
2. Enter the below code to within the step def page for the before hook

```
	   @Before 
	   public void setUp(){ 
		   WebDriver driver = getDriver();	
		   driver.get("https://www.linklaters.com/");
	   } 
```

3. A red squiggley line will appear under the Before hook.  Hover over and select import "import cucumber.api.java.Before;"
4. Enter the below close for the after hook
```
	   @After 
	   public void cleanUp(){ 
		   driver.close(); 
	   } 
```

5. A red squiggley line will appear under the after hook.  Hover over and select "import cucumber.api.java.After;"

