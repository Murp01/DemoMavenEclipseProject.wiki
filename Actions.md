What are Actions

Actions is a class for commands that take control of keyboard and mouse.  For example, when hover a mouse over a title to reveal a hidden drop down menu.  We need the driver to use the action.movetoelement() command.  Unlike other commands this will not be enough.  The command needs to be followed by an action to complete the method.  If we just want to hover the mouse over an element we fix .perform; after the method - see below

```
	        Actions action = new Actions(driver);	
                public void mouseOverCareersTitle(){
		action.moveToElement(header_Careers).perform();
	}
```

If we want to build multiple actions we need to used .build.perform(); See below for an example whereby a title is hovered over and a secondary navigation from a drop down box is selected.

```
Actions action = new Actions();
			action.moveToElement(driver.findElement(By.xpath("//div[@class='header__navDesktop']/ul/li/a[@href='/en/about-us']"))).click().build().perform();
```