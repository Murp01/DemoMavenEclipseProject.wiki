# Summary

### Is displayed

This method identifies if an element is displayed on page.  This is not to be mixed up with an assertion that will check if an element is available on a page.  Sometimes they are within the DOM but they are not visible on the screen

Example used

	public void insight_KeywordDisplay(){
		boolean status = TxtBox_Keyword.isDisplayed();
		System.out.println(status);
	}

This will only print out the boolean status to the console.  I'm sure an assertion would be much better but this will do for now.  Maybe add an if statement that will fail the test if not present (for now) 

Assert there is content within a paragraph

```
	String actualString = driver.findElement(By.xpath("//div[@class='accordionGeneral ui-accordion ui-widget ui-helper-reset']/div/p")).getText();
	System.out.println(actualString);
	Assert.assertFalse(actualString.isEmpty());
```

### Assert a captured value caught in a variable matches an expected string value

This is handy for when you have an expected value from a button, container, title, and you want to ensure that it is displayed correctly.


```
	@FindBy(how = How.XPATH, xpath = "(//span[@class='listCta__subtitle listCta__subtitle--top'])[1]")
	private WebElement peopleWidgetName01;
```


```
	public void assertPersonProfileName01(){
		String topName = peopleWidgetName01.getText();
		Assert.assertTrue(topName.equals("David Lopan"));
	}
```


## Assert hidden/enable

Stale element = element no longer visible in DOM