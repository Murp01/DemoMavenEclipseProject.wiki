Occasionally when clicking on a link a new tab or window will open.  When automating a test you need to direct the webdriver to switch to the newly opened window.

Create a for loop which uses a string variable for the windowhandle


`	@Given("^user enters \"([^\"]*)\" username$")`
	`public void user_enters_username(String username) throws Throwable {`
        `for (String windHandle : driver.getWindowHandles()) {`
            `driver.switchTo().window(windHandle);`
        `}`
        `driver.findElement(By.id("text")).sendKeys(username);  `
	`}`