Summary

```
String joeBox = driver.findElement(By.xpath("//div[@class='col-sm-4 lawyerSearch__resultItem']/*/span[1]")).getText();
```


```
	public void testMethod() throws InterruptedException{
		Thread.sleep(3000);
		List<WebElement> profileName = driver.findElements(By.xpath("//div[@class='col-sm-4 lawyerSearch__resultItem']/*/span[1]"));
		for (WebElement we: profileName) {
			String nameIs = we.getText();
			System.out.println(nameIs);
		}		
	}
```