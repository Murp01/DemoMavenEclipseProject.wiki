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

First occurrence

(//span[@class='listCta__subtitle listCta__subtitle--top'])[1]

second occurrence

(//span[@class='listCta__subtitle listCta__subtitle--top'])[2] 

### CSS Selector

(By.cssSelector("span[class='listCta__subtitle listCta__subtitle--top ellipsis']"))
