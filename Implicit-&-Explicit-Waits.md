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