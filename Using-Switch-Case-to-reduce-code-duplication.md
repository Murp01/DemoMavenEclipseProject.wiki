### Switch Case

Gherkin steps

```
	Given the user is on the Careers homepage
	And clicks on the "" link in the careers primary navigation 
```

Switch case in glue step def glue code

```
	@When("^clicks on the \"([^\"]*)\" link in the careers primary navigation$")
	public void clicking_on_the_link_in_the_careers_primary_navigation(String link) throws Throwable {
		switch(link) {
		case "About Us":
			driver.findElement(By.xpath("//a[@href='/en/about-us'][1]")).click();
			break;
		case "Client Services":
			driver.findElement(By.xpath("//a[@href='/en/client-services'][1]")).click();
			break;
		case "Sectors":
			driver.findElement(By.xpath("//a[@href='/en/sectors'][1]")).click();
			break;
		case "Find a Lawyer":
			driver.findElement(By.xpath("//a[@href='/en/find-a-lawyer'][1]")).click();
			break;
		case "Locations":
			driver.findElement(By.xpath("//a[@href='/en/locations'][1]")).click();
			break;
		case "Insights":
			driver.findElement(By.xpath("//a[@href='/en/insights'][1]")).click();
			break;
		case "Careers":
			driver.findElement(By.xpath("//a[@href='/en/careers'][1]")).click();
			break;	
		}
	}
```

The assertions for each case can be added within a separate switch case