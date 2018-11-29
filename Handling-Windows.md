Occasionally when clicking on a link a new tab or window will open.  When automating a test you need to direct the webdriver to switch to the newly opened window.

Create a for loop which uses a string variable that will contain the windowhandles

        for (String windHandle : driver.getWindowHandles()) {
            
        }

Now add the below line of code within the for loop's curly brackets to switch to the newly opened window

        for (String windHandle : driver.getWindowHandles()) {
            driver.switchTo().window(windHandle);
        }

The webdriver will now have switched windows and any code entered below the curly brackets will be executed on the new window.


	@Given("^user enters \"([^\"]*)\" username$")
	public void user_enters_username(String username) throws Throwable {
        for (String windHandle : driver.getWindowHandles()) {
            driver.switchTo().window(windHandle);
        }
        driver.findElement(By.id("text")).sendKeys(username);  
	}
