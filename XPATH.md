### Locating the webelements

Using driver.findby to capture the webelement

```
driver.findElement(By.xpath("(//span[@class='listCta__subtitle listCta__subtitle--top'])[1]"));
```

Using Page Object Facotry find by to capture the webelement

'''
	@FindBy(how = How.XPATH, xpath = "(//span[@class='listCta__subtitle listCta__subtitle--top'])[1]")
	private WebElement peopleWidgetName01;
'''
### Contains

//span[contains(text(),'Sort A-Z')]

### Xpath

//div[@class='col-xs-12']

### Xpath

//div[@class='header__navDesktop']/ul/li/a[@href='/en/early-careers']

### An nth occurrence of a webelement

First occurrence (using indexes)

(//span[@class='listCta__subtitle listCta__subtitle--top'])[1]

second occurrance

Using axes xpath (child sibling etc) 

This is an alternative to the index version above.  This is more precise as indexes can change

//div[@class='contentContainer is-active']//p[preceding-sibling::p[child::strong[text()='Closing Date:']]]

(//span[@class='listCta__subtitle listCta__subtitle--top'])[2] 

### CSS Selector

(By.cssSelector("span[class='listCta__subtitle listCta__subtitle--top ellipsis']"))
