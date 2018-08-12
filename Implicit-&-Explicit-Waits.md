## Explicit wait

### WebDriverWait class

The WebDriverWait class has a useful methods within its library that include 'Expected conditions' .  This is handy for when you need the browser to refresh or waiting until an elements state has changed (many more functions).

First use the below statement to Instantiate a WebDriverWait object

```WebDriverWait wait = new WebDriverWait();```

Below this add the object followed by '.' to display all the WebDriverWait methods.  Select 'until(function<? Super WebDriver , v >.  Overwrite 'arg' within the parameters and type 'ExpectedConditions' follow this by typing '.'.  A list of ExpectedConditions' methods will appear.  For example:

* ExpectedConditions.elementToBeClickable = locate an element on page (xpath, class, etc..)
* Expected conditions.urlMatches = wait until the url matches.  The argument will need to be the full url

After selecting the condition that will be used to assert the page is loaded simply type  the condition within the parameters.

```
WebDriverWait  wait =new WebDriverWait(driver,20);
wait.until(ExpectedConditions.urlMatches("https://www.linklaters.com/en/insights"));
```
Final code used within step definition.  This performs a hover over action on the primary navigation title, and select a secondary navigation from the drop down menu.  A wait is required for the items to appear on the dropdown menu.

```
Actions action = new Actions(driver);					

action.moveToElement(driver.findElement(By.xpath("//div[@class='header__navDesktop']/ul/li/a[@href='/en/earlycareers']"))).build().perform();
WebDriverWait wait = new WebDriverWait(driver, 15);
wait.until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//a[@href='/en/early-careers/our-opportunities']")));
driver.findElement(By.xpath("//a[@href='/en/early-careers/our-opportunities']")).click();
```


### Implicit Wait

```
driver.manage().timeouts().implicitlyWait(10, TimeUnit.SECONDS);
```

### JavascriptExecutor wait for page to load method

While trying to run a test that required the driver to hover over the primary nav and select a title, there was a problem where after selecting the first title and then hovering over the primary nav again, the driver could not select another title.  The console would state that an object could not be found.  After trying various webdriverwait methods the title could still not be selected (even wait until element is selectable?).  I was unable to find a Selenium command that would wait for the full page to load.  

I eventually looked up the best way to go about this and the solution lied in using JavascripExecutor command.  This is an interface that allows Selenium to execute Javadcript.  I will be going into more depth on this in another wikipage.  I created a method called jsWaitforPageToLoad.  This will run javascriptexecutor method that when called will force the test to wait until the webpage has fully loaded before proceeding.

As you can see I have not added a throwable error (an assertion failed.

```
	public void jsWaitforPageToLoad(){
		ExpectedCondition<Boolean> expectation = new
	            ExpectedCondition<Boolean>() {
	        public Boolean apply(WebDriver driver) {
	            return ((JavascriptExecutor) driver).executeScript("return document.readyState").toString().equals("complete");
	        }
	    };
	    try {
	        Thread.sleep(1000);
	        WebDriverWait wait = new WebDriverWait(driver, 30);
	        wait.until(expectation);
	    } catch (Throwable error) {
	        //Assert.fail("Timeout waiting for Page Load Request to complete.");
	    }
	}
```

## Thread.Sleep

```
Thread.sleep(5000);
```