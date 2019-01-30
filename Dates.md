Code that gets current date and string date from website.  It then asserts that the date is after the current date - checking closed date

```
	public void assertOpenVacancyDateNotExpired() throws ParseException{

		List<WebElement> dateBox = driver.findElements(By.xpath("//div[@class='contentContainer is-active']//p[preceding-sibling::p[child::strong[text()='Closing Date:']]]"));
		
		for (WebElement we: dateBox){
			DateFormat dateTimeFormat = new SimpleDateFormat(closeDateFormat);

			Date endDate = dateTimeFormat.parse(we.getText());

			if (new Date().after(endDate))
			{
				Assert.assertTrue(new Date().after(endDate));
			}
		}
	}
```