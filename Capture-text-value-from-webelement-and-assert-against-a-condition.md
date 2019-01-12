Summary

```
String joeBox = driver.findElement(By.xpath("//div[@class='col-sm-4 lawyerSearch__resultItem']/*/span[1]")).getText();
```

Method that will create a list of webelements from an xpath for a container and will print them all to the console.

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

The below method checks that each element in the list contains the string "ian".  The test is case sensitive so "Ian" will fail the test.

```
	public void testMethod() throws InterruptedException{
		Thread.sleep(3000);
		List<WebElement> profileName = driver.findElements(By.xpath("//div[@class='col-sm-4 lawyerSearch__resultItem']/*/span[1]"));
		for (WebElement we: profileName) {
			String nameIs = we.getText();
			if(nameIs.contains("ian")) {
				System.out.println("Contains ian");
			}
			else {
				System.out.println("Does not contain ian");
			}
		}		
	}
```

The below method checks that each element in the list contains the string "ian"  This test will convert the text from the webelement to lowercase to ensure that the test result passes even if the element uses capitals.

```
	public void testMethod() throws InterruptedException{
		Thread.sleep(3000);
		List<WebElement> profileName = driver.findElements(By.xpath("//div[@class='col-sm-4 lawyerSearch__resultItem']/*/span[1]"));
		for (WebElement we: profileName) {
			String nameIs = we.getText();
			nameIs = nameIs.toLowerCase();
			if(nameIs.contains("ian")) {
				System.out.println(nameIs + " Contains ian");
			}
			else {
				System.out.println(nameIs + " Does not contain ian");
			}
		}		
	}
```

Same test but using an assertion to pass/fail test
```
	public void testMethod() throws InterruptedException{
		Thread.sleep(3000);
		List<WebElement> profileName = driver.findElements(By.xpath("//div[@class='col-sm-4 lawyerSearch__resultItem']/*/span[1]"));
		for (WebElement we: profileName) {
			String nameIs = we.getText();
			nameIs = nameIs.toLowerCase();		
			assertTrue(nameIs.contains("ian"));
		}		
	}
```