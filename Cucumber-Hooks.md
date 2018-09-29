What are Cucumber hooks?


How to implement Cucumber hooks

Implement @Before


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

3. Enter the below close for the after hook
```

```

